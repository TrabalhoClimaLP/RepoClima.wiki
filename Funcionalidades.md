### 1. Integração com as APIs

#### API de Trânsito
* **Como funciona o back-end:** O arquivo `traffic.go` implementa o `TrafficClient`, que atua como proxy autenticado e cache em memória para a API do TomTom (mantendo a chave `TOMTOM_API_KEY` restrita ao servidor). Ele expõe endpoints para *tiles* raster de fluxo viário (`/api/traffic/tiles/{z}/{x}/{y}.png`) e para amostragem vetorial em até 6 trechos da rota (`POST /api/traffic/route`). Para não sobrecarregar o provedor nem bloquear o servidor, utiliza um semáforo de concorrência (`slots: make(chan struct{}, 6)`), um *pool* de até 3 *workers* paralelos (`sync.WaitGroup`), *timeouts* individuais por contexto (`context.WithTimeout`) e caches com expiração de 60 segundos (`flows` e `tiles`) protegidos por `sync.Mutex`:

```go
// traffic.go — Consulta paralela de trechos de trânsito com workers e timeout
func (c *TrafficClient) report(ctx context.Context, points []TrafficInput) TrafficReport {
	report := TrafficReport{Provider: "TomTom", Status: "not_configured", Samples: []TrafficSample{}, FetchedAt: time.Now().UTC()}
	if !c.configured() {
		return report
	}
	report.Status = "available"
	report.Samples = make([]TrafficSample, len(points))
	child, cancel := context.WithTimeout(ctx, 6*time.Second)
	defer cancel()
	jobs := make(chan int)
	var workers sync.WaitGroup
	for range min(3, len(points)) {
		workers.Add(1)
		go func() {
			defer workers.Done()
			for i := range jobs {
				item := TrafficSample{TrafficInput: points[i]}
				flow, err := c.flow(child, points[i].Position)
				if err != nil {
					item.Error = err.Error()
				} else {
					item.Flow = &flow
				}
				report.Samples[i] = item
			}
		}()
	}
	for i := range points {
		jobs <- i
	}
	close(jobs)
	workers.Wait()
	return report
}
```

* **Como funciona o front-end:** O hook `useTraffic` consulta o status e os trechos de fluxo da rota, enquanto o componente `NavigationMap.tsx` injeta tanto a camada raster (`tomtom-flow-layer`) quanto os segmentos vetoriais coloridos por severidade (`free`, `slow`, `heavy`, `closed`) diretamente abaixo da linha principal do trajeto:

```tsx
// NavigationMap.tsx — Camada vetorial de severidade de trânsito no mapa
m.addLayer({
  id: "traffic-segments-line",
  type: "line",
  source: "traffic-segments",
  layout: { "line-cap": "round", "line-join": "round" },
  paint: {
    "line-width": 5,
    "line-color": [
      "match",
      ["get", "severity"],
      "free", "#58be82",
      "slow", "#e6b455",
      "heavy", "#ef795e",
      "#ef4c68",
    ],
  },
});
```

* **O que isso proporciona ao usuário:** Permite visualizar em tempo real onde há fluxo livre, lentidão, trânsito intenso ou vias interditadas tanto no mapa geral quanto nos trechos específicos do caminho, sem expor chaves de API e sem impedir o traçado da rota caso o serviço de trânsito fique temporariamente indisponível.

---

#### APIs de Clima
* **Como funciona o back-end:** Para cada lote de pontos, o servidor consulta **três fontes em paralelo** em `route_weather.go`: a previsão **Open-Meteo**, a previsão **MET Norway** e o radar **RainViewer**. A função `weatherBatch` dispara três *goroutines* (`sync.WaitGroup`) com prazo comum (`context.WithTimeout`), e a função determinística `consolidate` (`weather_consensus.go`) aplica a regra da chuva:
  * **O radar decide a chuva:** `weather_radar.go` lê a cor do pixel do ponto na mesma imagem suavizada que o mapa mostra e a compara com a escala de cores do RainViewer. A partir do bege claro (~10 dBZ) é chuva, com intensidade pela cor: **garoa**, **chuva**, **chuva forte** ou **tempestade**. Os cinzas abaixo disso são eco fraco e deixam o céu "Nublado".
  * **A Open-Meteo dá o resto:** temperatura, céu e visibilidade e, quando não há radar recente no ponto, também a chuva (precipitação dos últimos 15 minutos, limiar de 0,1 mm).
  * **O MET Norway é reserva:** como só atualiza de hora em hora, não vota; é usado apenas se a Open-Meteo falhar ou tiver dado com mais de 30 minutos.
  * O resultado informa as fontes (`rain_sources`) e se radar e previsão concordaram (`rain_consensus`: `agree`, `disagree` ou `single`, quando não há radar).

  O cache do MET Norway usa canais de coordenação (`metPending`) para que várias *goroutines* pedindo a mesma célula de `0,01°` aguardem uma única requisição, e cada *tile* do radar é baixado uma única vez por quadro (`sync.Once`):

```go
// route_weather.go — Disparo paralelo das três fontes meteorológicas
func (a *API) weatherBatch(ctx context.Context, points []Coordinate) []WeatherSample {
	child, cancel := context.WithTimeout(ctx, a.weatherTimeout)
	defer cancel()
	var primary []*WeatherData
	var second []*metHour
	var radar []radarObs
	var sources sync.WaitGroup
	sources.Add(3)
	go func() { defer sources.Done(); primary = a.openMeteoBatch(child, points) }()
	go func() { defer sources.Done(); second = a.metNorwayBatch(child, points) }()
	go func() { defer sources.Done(); radar = a.radarRainBatch(child, points) }()
	sources.Wait()
	// ... consolidate: o radar decide a chuva, a Open-Meteo dá temperatura e céu
}
```

* **Como funciona o front-end:** O `App.tsx` consulta periodicamente as condições atuais do centro visível do mapa (`fetchWeather`) e o radar observado (`fetchRadar` do RainViewer), exibindo o cartão climático no topo da tela e animando a camada de radar (`rainviewer-layer` + `RainAtmosphere`) sobre o mapa:

```tsx
// App.tsx — Cartão de clima atual no topo da tela
<div className="top-weather">
  <span className="weather-icon">
    <WeatherIcon
      code={currentWeather?.code}
      raining={rainState(currentWeather) === "rain"}
      isDay={currentWeather?.is_day}
      size={28}
    />
  </span>
  <div>
    <strong>{currentWeather ? `${Math.round(currentWeather.temperature_c)}°` : "Consultando…"}</strong>
    <small>{currentWeather ? `${currentWeather.condition} · consultado ${formatTime(weatherCheckedAt ?? currentWeather.at)}` : "Condições atuais"}</small>
  </div>
</div>
```

* **O que isso proporciona ao usuário:** O que o app diz sobre a chuva em cada trecho é o mesmo que o radar mostra no mapa, com a intensidade (de garoa a tempestade), em vez de uma previsão genérica para a região, combinado com temperatura, precipitação em milímetros e visibilidade.

---

### 2. Desenho de rota
* **Como funciona o back-end:** Ao receber origem e destino, o servidor consulta o motor de roteamento **OSRM** para obter a geometria GeoJSON da rota (`LineString`), a distância total em metros, a duração estimada e as instruções de manobra passo a passo, além de calcular o acesso à via mais próxima (`origin_access`) quando o usuário inicia o trajeto fora de uma rua mapeada (como dentro de um parque ou estacionamento).
* **Como funciona o front-end:** No `NavigationMap.tsx`, a geometria recebida é vinculada à fonte GeoJSON `route` e desenhada em duas camadas sobrepostas (`route-casing` para o contorno escuro de contraste e `route-line` em azul claro), acompanhada de uma linha tracejada (`road-access-line`) até a via mais próxima e marcadores de origem/destino. Durante a condução (`screen === "driving"`), a câmera ajusta inclinação (*pitch*), zoom e rotação (*bearing*) em terceira pessoa acompanhando o GPS real:

```tsx
// NavigationMap.tsx — Atualização da geometria da rota e ajuste de câmera
const route = m.getSource("route") as mapboxgl.GeoJSONSource;
route.setData(
  props.journey
    ? { type: "Feature", properties: {}, geometry: props.journey.route.geometry }
    : empty,
);
if (props.journey && props.screen === "preview") overview();
if (props.screen === "driving") recenter();
```

* **O que isso proporciona ao usuário:** Oferece visualização clara do traçado completo na prévia, transição fluida para navegação curva a curva em terceira pessoa com instruções por voz e recálculo automático caso o motorista saia da rota.

---

### 3. Verificação de chuva na rota
* **Como funciona o back-end:** A função `spacedRouteSamples` (`route_weather.go`) percorre a geometria da rota e distribui pontos de amostragem em intervalos regulares (a cada 1 km em trajetos urbanos, 2,5 km em médios e 10 km em viagens longas, sempre incluindo saída e destino). Em seguida, `weatherPool` divide os pontos que não estão em cache em lotes de até 25 coordenadas e os processa em paralelo com um *pool* de *workers* (`sync.WaitGroup`), preservando a ordem exata ao longo do percurso:

```go
// route_weather.go — Pool de workers para avaliar lotes de pontos da rota em paralelo
for range min(a.workers, (len(missing)+24)/25) {
	workers.Add(1)
	go func() {
		defer workers.Done()
		for indices := range jobs {
			positions := make([]Coordinate, len(indices))
			for j, i := range indices {
				positions[j] = points[i].Position
			}
			values := a.weatherBatch(ctx, positions)
			for j, i := range indices {
				result[i].Weather = values[j].Weather
				result[i].Error = values[j].Error
			}
		}
	}()
}
```

* **Como funciona o front-end:** No painel de prévia (`App.tsx`), o componente renderiza uma linha do tempo horizontal (`.weather-timeline`) exibindo temperatura, precipitação (`mm`) e visibilidade para cada trecho. Paralelamente, o `NavigationMap.tsx` cria marcadores interativos (`.route-weather-marker`) ao longo da linha da rota que abrem um *popup* com condição, temperatura, precipitação, horário do dado e as fontes usadas (por exemplo, "Open-Meteo + RainViewer"), avisando quando a previsão diverge do radar:

```tsx
// App.tsx — Linha do tempo meteorológica ponto a ponto na prévia da rota
<div className="weather-timeline">
  {routeWeather.points.map((sample, i) => (
    <div key={i}>
      <small>{i === 0 ? "Saída" : i === routeWeather.points.length - 1 ? "Destino" : formatDistance(sample.distance_m)}</small>
      <WeatherIcon code={sample.weather?.code} raining={rainState(sample.weather) === "rain"} isDay={sample.weather?.is_day} />
      <strong>{sample.weather ? `${Math.round(sample.weather.temperature_c)}°` : "—"}</strong>
      <span>{sample.weather ? `${sample.weather.precipitation_mm.toLocaleString("pt-BR")} mm` : "Sem dados"}</span>
    </div>
  ))}
</div>
```

* **O que isso proporciona ao usuário:** Permite saber antecipadamente não apenas se chove na origem ou no destino, mas em qual quilômetro exato do caminho há precipitação ou baixa visibilidade, inclusive com alertas à frente durante a direção.

---

### 4. Opção de rota sem chuva
* **Como funciona o back-end:** Quando o parâmetro `avoid_rain=true` é enviado na requisição de planejamento de rota, o back-end solicita alternativas de trajeto ao OSRM, executa em paralelo a amostragem meteorológica (`weatherPool`) e o trânsito do TomTom sobre cada candidata e escolhe a melhor (`betterRouteCandidateWithMode` em `route_alternatives.go`): primeiro a que tem menos trechos interditados, depois a com menos pontos e menor intensidade de chuva e, por fim, a mais rápida. Os metadados (`route_selection.avoided_rain`) informam se foi possível desviar totalmente da precipitação.
* **Como funciona o front-end:** O usuário pode ativar a opção **"Evitar chuva ao traçar rotas"** tanto na tela inicial quanto diretamente na prévia do trajeto por meio da função `toggleAvoidRain` (`App.tsx`). Ela começa sempre desligada, por ser uma escolha para cada viagem. Ao ligar, a rota é recalculada com a mesma origem e destino e um *toast* explica o resultado; quando não há alternativa seca, o aviso aparece em amarelo:

```tsx
// App.tsx — Alternância dinâmica para buscar rota alternativa sem chuva
const result = await planJourney(originPoint, destination.position, request.signal, next);
setJourney(result);
setToast(
  result.route_selection?.avoided_rain
    ? "Rota alternativa aplicada para evitar chuva."
    : result.route_selection?.rain_points === 0
      ? "Rota livre de chuva selecionada."
      : "Sem alternativa seca disponível; mantendo menor exposição à chuva.",
);
```

* **O que isso proporciona ao usuário:** Dá ao motorista ou motociclista controle ativo para priorizar trajetos secos ou com menor exposição à chuva com um único toque, sem precisar testar caminhos manualmente.

---

### 5. Pesquisa de pontos de interesse

* **Como funciona o back-end:** O arquivo `place_suggestions.go` processa tanto sugestões em tempo real (`GET /api/places/suggest`) quanto buscas explícitas (`GET /api/places`). Para termos genéricos (como `"farmácia"`, `"mercado"`, `"posto"`), a função `suggestionCategory` mapeia o texto normalizado para IDs oficiais de categoria POI do TomTom (`/search/2/nearbySearch/.json`), evitando que estabelecimentos sem a palavra-chave no nome (como *"Drogasil"*) sejam omitidos. O servidor solicita até 100 candidatos (`limit=100`), filtra entradas inválidas ou mal classificadas (`nonEstablishment`, `beautyBusinessName`), avalia tempos de deslocamento em lote via OSRM (`travelTimes`) e, caso uma busca genérica encontre menos de 6 locais abertos no raio inicial, triplica o raio uma vez (até no máximo 20 km). O acesso à API externa é protegido por um canal com buffer (`gate chan struct{}`) e cache em memória com expiração de 10 minutos:

```go
// place_suggestions.go — Busca por categoria semântica e expansão inteligente de raio
if generic && radius > 0 && radius < 20000 && countWithHours(places) > 0 &&
	countOpenPlaces(withOpeningStatus(places, time.Now())) < listSuggestions {
	expandedRadius := min(radius*3, 20000.0)
	if expanded, expErr := a.fetchTomTomCandidates(ctx, p, q, mode, category, generic, expandedRadius); expErr == nil && len(expanded) > len(places) {
		places = expanded
	}
}
```

* **Como funciona o front-end:** O componente `DestinationSearch.tsx` implementa *debounce* de 400 ms durante a digitação e cancelamento automático de requisições obsoletas via `AbortController`. Ao clicar na lupa, dispara a busca explícita; ao clicar em **"Ver no mapa"**, solicita até 30 resultados (`MAP_RESULTS`) que são renderizados no `NavigationMap.tsx` como pinos clicáveis com enquadramento automático (`fitBounds`), acompanhados de um painel superior centralizado para limpar os marcadores:

```tsx
// DestinationSearch.tsx — Busca com debounce e cancelamento via AbortController
useEffect(() => {
  controller.current?.abort();
  setResults([]);
  setMessage("");
  setBusy(false);
  setActiveIndex(-1);
  const value = query.trim();
  if (!composing && !locating && value.length >= 3)
    timer.current = setTimeout(() => void search(value), 400);
  return () => {
    if (timer.current !== null) clearTimeout(timer.current);
    controller.current?.abort();
  };
}, [query, composing, locating, search]);
```

* **O que isso proporciona ao usuário:** Permite encontrar estabelecimentos próximos mesmo pesquisando apenas pela categoria, alternar facilmente entre a lista detalhada (com distância em linha reta e tempo estimado de carro) e a visualização panorâmica de até 30 pinos no mapa, sem lentidão ou resultados desatualizados durante a digitação.

---

### 6. Verificação de horários de abertura e fechamento

* **Como funciona o back-end:** Em `place_hours.go`, os intervalos de funcionamento retornados pelo TomTom (`openingHours=nextSevenDays`) são convertidos para o fuso horário local e fundidos quando contínuos (`openRanges`). A função `statusFromRanges` calcula o horário exato de chegada (`arrival := now.Add(travel)`) somando o momento atual ao tempo de viagem estimado (`DurationS`), classificando cada estabelecimento em `ABERTO_24H`, `VIÁVEL`, `FECHANDO_EM_BREVE` ou `FECHADO`. Mesmo quando os locais vêm do cache, `withOpeningStatus` recalcula o status para o instante atual e `sortPlacesByAvailability` ordena os resultados priorizando locais abertos (mantendo no topo estabelecimentos sem horário informado apenas se estiverem mais próximos que o local aberto mais perto):

```go
// place_hours.go — Cálculo do status com base no horário estimado de chegada
func statusFromRanges(ranges []openRange, now time.Time, travel time.Duration) string {
	if len(ranges) == 0 {
		return ""
	}
	arrival := now.Add(travel)
	for _, r := range ranges {
		if arrival.Before(r.start) || !arrival.Before(r.end) {
			continue
		}
		switch {
		case r.end.Sub(r.start) >= 24*time.Hour:
			return StatusAberto24h
		case r.end.Sub(arrival) <= fechandoEmBreveMin*time.Minute:
			return StatusFechandoEmBreve
		default:
			return StatusViavel
		}
	}
	return StatusFechado
}
```

* **Como funciona o front-end:** O módulo `placeStatus.ts` traduz os códigos para rótulos claros (`"Aberto na chegada"`, `"Fecha logo após chegar"`, `"Fechado na chegada"`, `"Horário não informado"`) e espelha a mesma lógica de ordenação do servidor (`sortPlaces`). No mapa (`NavigationMap.tsx`), cada pino recebe uma identidade visual distinta: pino verde para locais abertos, pino azul acinzentado para horário não informado e um ponto branco discreto com rótulo em vermelho para locais fechados na chegada. Na tela de prévia do trajeto (`App.tsx`), caso o usuário selecione um destino que estará fechado ou prestes a fechar ao chegar, um alerta contextual é exibido antes de iniciar a navegação:

```tsx
// NavigationMap.tsx — Diferenciação visual de pinos por disponibilidade na chegada
const stClass = statusClass(place.status);
const isClosed = stClass === "closed";

const element = document.createElement("button");
element.type = "button";
element.className = `place-pin is-${stClass}`;
if (isClosed) {
  const dot = document.createElement("span");
  dot.className = "place-closed-dot";
  element.append(dot);
} else {
  element.innerHTML = pinMarkup;
}
```

* **O que isso proporciona ao usuário:** Evita viagens perdidas até estabelecimentos que estão abertos no momento da busca, mas que já estarão fechados quando o motorista concluir o percurso, destacando visualmente tanto na lista quanto no mapa quais opções são realmente viáveis.

---

### 7. Agendamento de compromissos

* **Como funciona o back-end:** O arquivo `appointments.go` implementa o `AppointmentStore` (protegido por `sync.RWMutex` com gravação atômica em arquivo temporário `data/appointments.json`) e o agendador concorrente `startAppointmentScheduler`. A cada 15 segundos, uma *goroutine* em segundo plano busca compromissos nas próximas 3 horas e distribui a avaliação para um *pool* fixo de *workers* (`checkAppointments`). Para cada compromisso, `evaluateAppointment` dispara duas *goroutines* em paralelo (`sync.WaitGroup`): uma consulta a rota atual no OSRM para verificar se `now >= EventTime - (travelDuration + LeadMinutes)` (gerando o alerta `"Hora de sair"`), e a outra consulta a previsão horária da Open-Meteo (`forecastAt`) caso o evento seja ao ar livre (`IsOutdoor`), gerando o alerta `"Alerta de chuva"`:

```go
// appointments.go — Avaliação paralela de tempo de saída e previsão de chuva por compromisso
func (a *API) evaluateAppointment(ctx context.Context, appt Appointment, now time.Time) {
	var wg sync.WaitGroup

	if !appt.DepartureNotified && appt.Origin != nil {
		wg.Add(1)
		go func() {
			defer wg.Done()
			route, err := a.route(ctx, []Coordinate{*appt.Origin, appt.Destination})
			if err != nil {
				return
			}
			leaveBy := appt.EventTime.Add(-(time.Duration(route.DurationS)*time.Second + time.Duration(appt.LeadMinutes)*time.Minute))
			if !now.Before(leaveBy) {
				_, _ = a.appointments.recordNotification(appt.ID, "departure", "Hora de sair", "...")
			}
		}()
	}

	if appt.IsOutdoor && !appt.WeatherNotified {
		wg.Add(1)
		go func() {
			defer wg.Done()
			weather, err := a.forecastAt(ctx, appt.Destination, appt.EventTime)
			if err == nil && weather.Raining {
				_, _ = a.appointments.recordNotification(appt.ID, "weather", "Alerta de chuva", "...")
			}
		}()
	}
	wg.Wait()
}
```

* **Como funciona o front-end:** O componente `AppointmentsModal.tsx` permite cadastrar compromissos capturando automaticamente a localização GPS atual como ponto de saída, escolhendo o destino no DF, o horário, a antecedência desejada (`0` a `60 min`) e se o evento é ao ar livre, além de permitir atualizar o ponto de saída na aba **Agenda** caso o usuário mude de lugar antes do evento. Quando um alerta é gerado, o hook `useAppointments` aciona o overlay `AppointmentAlertOverlay` na tela principal com ações rápidas para traçar a rota imediatamente, adiar (*snooze* de 1, 2, 5 ou 10 minutos) ou dispensar o aviso:

```tsx
// AppointmentsModal.tsx — Envio do formulário de agendamento com antecedência e GPS
await onSchedule({
  title: title.trim(),
  origin: finalOrigin,
  origin_label: finalLabel,
  destination: selectedPlace.position,
  destination_label: selectedPlace.name,
  event_time: parsedDate.toISOString(),
  is_outdoor: isOutdoor,
  lead_minutes: leadMinutes,
});
```

* **O que isso proporciona ao usuário:** Transforma o aplicativo em um assistente proativo que acompanha a agenda do usuário, avisando o momento exato de sair de casa ou do trabalho conforme o tempo real de deslocamento e alertando antecipadamente caso haja previsão de chuva em compromissos ao ar livre.