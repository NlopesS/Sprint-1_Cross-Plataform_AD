🌿 Projeto VEGIA — Monitoramento Inteligente de Vegetação
Plataforma Web de Inteligência Geospacial para Gestão de Vegetacão

👥 Integrantes

João Victor Alves de Abreu 

Rodrigo Kenshin Viana Matayoshi

Luiz Henrique Barbosa Dias

Nathan Lopes Silva

🚨 O Problema Focado
O monitoramento da vegetação depende de vistorias visuais lentas e amostragem manual. A falta de dados contínuos gera dois grandes problemas para a concessionária Motiva: o risco iminente de acidentes por falta de visibilidade e a aplicação de penalidades contratuais automáticas por órgãos reguladores (ARTESP/ANTT) caso a vegetação ultrapasse os limites estabelecidos (como o teto estrito de 30 cm de altura).

🎯 A Persona
Engenheiro(a) de Operações e Gestão de Contratos da CCR Motiva.
Profissional responsável por garantir o cumprimento das metas regulatórias de conservação e evitar multas severas. Precisa de uma visão macro da rodovia em tempo real para direcionar as frentes de Roçada Mecânica antes que os prazos legais (Deadlines) de inconformidade expirem.

💡 A Solução: Plataforma VEGIA
O VEGIA é um ecossistema de monitoramento automatizado que consome imagens do satélite Sentinel-2 para calcular índices biofísicos da vegetação (NDVI e IRC). A plataforma traduz dados complexos de satélite em um painel operacional intuitivo, mapeando automaticamente os pontos críticos da rodovia, gerando alertas instantâneos parametrizados pelas cláusulas da ARTESP e calculando a altura estimada do mato para gerar relatórios de conformidade prontos para auditoria.

🛠️ Stack Tecnológica Utilizada
Frontend: ReactJS estruturado via Lovable, garantindo alta fidelidade visual, mapas interativos dinâmicos e painéis de dados responsivos.

Backend & Processamento: Python com bibliotecas espaciais (Geopandas) para processamento, filtragem e renderização das camadas de satélite (Sentinel-2).

Banco de Dados & Cloud: Estrutura em nuvem (Azure/Google Cloud) para armazenamento histórico de leituras e orquestração dos scripts de sincronização diária.
