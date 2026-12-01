# Contextualização do Projeto

O **Paondi?** foi idealizado a partir da realidade de quem se desloca pelo Distrito Federal. Situados no Cerrado brasileiro, Brasília e suas regiões administrativas enfrentam forte volatilidade climática, enquanto o desenho urbano disperso e a alta densidade populacional tornam a população muito dependente do transporte rodoviário, público ou particular.

Em deslocamentos diários de longa distância durante o período chuvoso, o cidadão frequentemente atravessa microclimas distintos ao longo de um único trajeto — cenário que previsões meteorológicas genéricas para toda a região metropolitana não conseguem representar com precisão. Diante desse problema, o **Paondi?** monitora as condições reais ao longo de cada percurso e cruza esses dados com tempo de deslocamento, rotas alternativas e disponibilidade dos estabelecimentos no horário previsto de chegada.

## Principais funcionalidades

O **Paondi?** visa organizar a experiência de deslocamento em cinco recursos principais:

* **Clima em Tempo Real e Radar Interativo no Mapa:** Logo ao abrir o aplicativo, o usuário visualiza as condições climáticas atuais da região (temperatura, precipitação e condição do tempo) e pode ativar a camada de radar de chuva sobre o mapa noturno, navegando pela linha do tempo das últimas duas horas, ajustando a transparência e observando animações visuais apenas onde há chuva real detectada.
* **Trânsito ao Vivo:** Com um toque no controle de trânsito, as vias passam a exibir cores indicando fluxo livre, lentidão, congestionamento intenso ou interdições, além de exibir alertas preventivos caso surja algum bloqueio ou lentidão relevante nos trechos à frente durante a navegação.
* **Busca Inteligente com Horário de Funcionamento na Chegada:** Ao digitar o nome de um local, endereço ou uma categoria genérica (como *"farmácia"*, *"mercado"* ou *"posto"*), o usuário recebe sugestões ordenadas pela viabilidade real no momento em que chegar ao destino — sabendo de antemão se o local estará aberto, 24 horas, prestes a fechar ou já fechado ao fim do trajeto, seja na lista ou por meio dos pinos coloridos espalhados no mapa.
* **Roteamento Sensível à Chuva e Navegação Curva a Curva:** Antes de iniciar a viagem, o usuário confere uma linha do tempo climática ao longo de todo o percurso e pode ativar a opção **"Evitar chuva"**, fazendo com que o aplicativo busque automaticamente um caminho alternativo seco ou com menor exposição à precipitação. Durante o trajeto, a câmera em terceira pessoa acompanha o veículo com instruções visuais e por voz e recalcula o caminho caso o motorista saia da rota.
* **Agendamento de Compromissos com Alertas Proativos:** O usuário pode cadastrar compromissos informando destino, horário, antecedência desejada e se o evento é ao ar livre. O sistema monitora continuamente o tempo de deslocamento e a previsão do tempo para avisar o momento exato de sair e alertar caso haja previsão de chuva no local do evento, permitindo traçar a rota com um toque, adiar o aviso (*snooze*) ou atualizar o ponto de saída se mudar de endereço antes da hora.

## Público-Alvo da Aplicação
O público-alvo engloba qualquer pessoa no Distrito Federal que precise se deslocar para compromissos e deseje tomar decisões informadas sobre clima, trânsito e funcionamento de locais, com destaque para:
1. **Entregadores de aplicativo:** Motociclistas que buscam rotas alternativas para evitar trechos com chuva.
2. **Estudantes da UnB:** Moradores de regiões mais afastadas que acompanham as condições de trânsito para decidir seus trajetos e linhas de ônibus até os campi.
3. **Praticantes de esportes ao ar livre:** Usuários que precisam verificar a previsão de chuva no local e horário exatos da atividade.
4. **Cidadãos em busca de serviços essenciais:** Pessoas que precisam localizar estabelecimentos abertos fora do horário comercial, como farmácias e postos de combustível.

# Especificações Técnicas

## Stack Tecnológica e Requisitos de Ambiente
* **Back-end:** Desenvolvido em **Go 1.24.0** utilizando exclusivamente a biblioteca padrão (`net/http`, `sync`, `encoding/json`, `context`), sem dependências externas (`go.sum`).
* **Front-end:** Construído com **React**, **TypeScript** e **Vite** (requer **Node.js 22.12+** ou 24 LTS), estruturado como **PWA** (*Progressive Web App*) com suporte a instalação em dispositivos móveis.
* **Renderização de Mapas:** Utiliza **Mapbox GL JS** (estilo escuro `dark-v11`) quando `VITE_MAPBOX_TOKEN` está configurado, contando com fallback nativo equivalente em **MapLibre GL + OpenFreeMap** para operação sem chave de mapa.
* **Persistência:**
  * **Cliente (`localStorage`):** Histórico de buscas, lugares salvos, filtros de radar/trânsito e posição de câmera armazenados localmente na chave versionada `paondi_state_v1`.
  * **Servidor:** Caches em memória volátil protegidos por *mutex* com expiração por TTL e persistência atômica em disco (`data/appointments.json`) para compromissos e notificações.

---

## APIs Externas Integradas

| Serviço / Provedor | Finalidade no Sistema | Política de Cache e Limites |
| :--- | :--- | :--- |
| **OSRM** (`router.project-osrm.org`) | Cálculo de geometria (`LineString` GeoJSON), distância, duração base, manobras passo a passo e ajuste à via mais próxima (`nearest`). | Consultas diretas via back-end com *timeout* controlado por contexto. |
| **TomTom Search API** (`api.tomtom.com`) | Autocompletar preditivo (raio de 15 km), busca semântica por categorias de POIs (raio de 5 km a 15 km, expansível até 20 km) e horários de funcionamento (`nextSevenDays`). | Proxy autenticado no Go; limite de **1 req/s** via canal semáforo e cache de **10 minutos**. |
| **TomTom Traffic API** (`api.tomtom.com`) | Camada raster transparente de fluxo viário (`/api/traffic/tiles/{z}/{x}/{y}.png`) e amostras vetoriais de velocidade/interdição em até 6 trechos da rota. | Proxy autenticado no Go; até **6 requisições simultâneas** (3 *workers*) e cache de **1 minuto** para *tiles* e segmentos. |
| **Open-Meteo** (`api.open-meteo.com`) | Fonte meteorológica principal para temperatura, código WMO, precipitação acumulada (15 min) e visibilidade horária. | Consultas em lotes de até **25 coordenadas** por requisição, limite de **8 consultas simultâneas** e cache de **1 minuto**. |
| **MET Norway Locationforecast 2.0** | Previsão de reserva, sem necessidade de chave: só é usada quando a Open-Meteo não responde ou tem dado com mais de 30 minutos. Como atualiza de hora em hora, não vota sobre a chuva. | Cache de **3 horas** por célula geográfica de `0,01°` (~1 km), respeitando os termos de uso do provedor. |
| **RainViewer** (`api.rainviewer.com`) | Manifesto e *tiles* raster de radar meteorológico das últimas 2 horas (intervalos de ~10 min, até zoom 7), exibidos no mapa. O back-end também lê a cor do *tile* mais recente em cada ponto da rota para **decidir se chove e com que intensidade**. | Manifesto em cache de **3 minutos**; cada *tile* do quadro atual é baixado **uma vez** (`sync.Once`) e compartilhado entre as consultas. Quadro com mais de 30 minutos não é usado. |
| **Nominatim (OSM)** | Busca explícita de endereços e logradouros do Distrito Federal. | Máximo de **1 req/s** e cache de **10 minutos** (nunca usado para autocompletar). |

---

## Arquitetura de Concorrência, Resiliência e Segurança
* **Isolamento de Credenciais:** Chaves sensíveis (como `TOMTOM_API_KEY`) permanecem exclusivamente no servidor (`backend/.env.local`), sendo injetadas apenas nas requisições feitas pelo proxy Go — nunca expostas ao navegador ou em mensagens de erro.
* **Amostragem Meteorológica Paralela:** O trajeto é amostrado por distância acumulada (a cada 1 km em rotas até 25 km, 2,5 km até 100 km e 10 km acima disso), processado por **4 *goroutines* concorrentes** em lotes de até 25 pontos com prazo global de 35 segundos.
* **Degradação Graciosa e Contratos de Erro:** Falhas ou *timeouts* em APIs secundárias (clima, trânsito ou sugestão de locais) nunca bloqueiam o traçado da rota principal; respostas de erro seguem o padrão estruturado `{"error":{"code":"...","message":"..."}}` com status HTTP semânticos (`400`, `415`, `502`, `504`).
* **Garantia de Qualidade:** Suíte automatizada com **63 testes em Go** (unitários e de concorrência, executados com `go test -race` e APIs externas simuladas por `httptest`), **44 testes unitários** no front-end com **Vitest** e **20 testes de ponta a ponta** (E2E) com **Playwright**. Os comandos estão em [Como Executar a Aplicação Localmente](Como-Executar-a-Aplicação-Localmente).

---

## Limitações Conhecidas
* **Duração da rota:** o tempo do OSRM não considera o trânsito em tempo real; o trânsito do TomTom aparece no mapa e nos trechos da rota, mas não altera o horário de chegada.
* **Desvio de vias fechadas:** depende de o OSRM oferecer rotas alternativas, o que é raro em trajetos curtos. Quando todas as alternativas passam pela via fechada, a rota é mantida; o trecho fechado aparece no mapa e no aviso "Via fechada" durante a navegação.
* **Radar:** a cobertura depende dos radares regionais do RainViewer; sem quadro recente (até 30 min), a chuva volta a ser decidida apenas pela previsão da Open-Meteo.
* **Previsão no compromisso:** o alerta de chuva usa a previsão horária da Open-Meteo para o horário do evento, não o radar.
* **Chave do TomTom:** sem `TOMTOM_API_KEY`, o app funciona, mas sem trânsito, busca por categoria e horários de funcionamento.