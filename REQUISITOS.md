Requisitos Funcionais:

Integração Sentinel-2:

O sistema deve processar periodicamente os dados de leitura de satélite,
exibindo o carimbo de data/hora da última atualização (ex: Última leitura Sentinel-2).

Mapa NDVI em Tempo Real:

O sistema deve plotar na tela principal o traçado da rodovia (Rodoanel SP-021) segmentado e sinalizado por cores de criticidade (Saudável, Atenção, Crítico).

Painel de Métricas Globais:

O dashboard deve exibir os KPIs consolidados: Cobertura Total (em km), quantidade de Trechos Críticos, Média Global de NDVI e Meração de IRC Médio.

Central de Alertas por KM:

O sistema deve listar cronologicamente as inconformidades detectadas,
indicando o KM exato, nível de severidade, a altura estimada da vegetação e o código da cláusula regulatória infringida (Ex: ARTESP CL-04.2).

Relatório de Conformidade:

O sistema deve calcular o percentual geral de conformidade da rodovia (ex: 83%) e categorizar os pontos em uma listagem detalhada.

Rastreamento de Prazos (Deadlines):

A tabela de detalhamento deve exibir de forma explícita a data limite (Deadline) para a execução do serviço de Roçada Mecânica a fim de evitar multas.

Exportação de Dados:

O usuário deve conseguir exportar os relatórios consolidados em formato PDF ou as tabelas de segmentos em formato CSV.


Requisitos Não Funcionais:

Controle de Acesso Baseado em Perfis - RBAC:

O sistema deve garantir diferentes níveis de permissão;
por exemplo, apenas engenheiros/gestores podem exportar relatórios oficiais para a ARTESP,
enquanto operadores de campo possuem apenas visão de consulta e edição de status.

Criptografia de Dados:

Todos os dados trafegados entre o frontend (React) e o backend (Python) devem utilizar o protocolo seguro HTTPS com criptografia TLS 1.3.

Auditoria de Ações - Logs:

O sistema deve registrar um histórico imutável (log) de qualquer alteração crítica,
identificando qual usuário (por exemplo, Motivaccr@gmail.com) alterou o status ou o prazo de uma roçada mecânica.


Restrições Técnicas do Projeto:

Resolução Espacial do Satélite: 

O satélite Sentinel-2 possui uma resolução óptica nativa (geralmente bandas de 10m).
Pequenos focos isolados de vegetação menores que a área de pixel do satélite podem exigir calibração complementar.

Dependência de Condições Atmosféricas:

Coberturas de nuvens densas podem obstruir a leitura óptica do satélite em determinados dias,
exigindo que o sistema mantenha em cache a "Última Leitura Válida" com transparência para o usuário.
