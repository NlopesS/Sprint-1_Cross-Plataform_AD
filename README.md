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


Preview Do Site:

https://preview--vegiamap-conformance-hub.lovable.app/?__lovable_token=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoiWWp0VUl5Rkl0bGVnMmx6R2QyaWtBanp3WFZhMiIsInByb2plY3RfaWQiOiIwNzBjYThhOS05ZjQ5LTQwNDAtYTg0Yi0zMjU5ZWJjZTFhNGEiLCJhY2Nlc3NfdHlwZSI6InByb2plY3QiLCJpc3MiOiJsb3ZhYmxlLWFwaSIsInN1YiI6IjA3MGNhOGE5LTlmNDktNDA0MC1hODRiLTMyNTllYmNlMWE0YSIsImF1ZCI6WyJsb3ZhYmxlLWFwcCJdLCJleHAiOjE3Nzk3MTAyNjMsIm5iZiI6MTc3OTEwNTQ2MywiaWF0IjoxNzc5MTA1NDYzfQ.JHNPys0GMvjtNWS3wf_vfPxiHjTGiPV2z3KkHWuj9YS82IQ0XfSzHnjufuVu6gHwW0SCN4rJK74cSoZMlt1_i0e1A5yYlIjEOEZFODZbxbPsBWTHi4a810xVBqz_Wi02l9mRLPfG8K-ubAs5hkBsOqMVY-ojHwh_gaJY3LSv255EFcAE_uLbrSPLJN7n8Z5DFXHvoZHMgUMwF8sgpugcz30Az7_cAGj1sfRWPJxOdZ94KSlJ3G_2B0tW0HnQh_aX3vr2w5o-u0cewonAVrcEH31dxJr1h29OxkImCR9-lYJ0SR3yD4InYAjy-zUavyZCxKO5VgPhhAqkZIITIkQu4HPu8dRrMnpf2NxR8JP-igWb_JQyJIoXB6wAsFzvBoWYsrgig8Lk42NFSsZmeLEyv84j9w1do4GwzbvxF1f7rHEyOEZjxehlMzMU3iFdkAs6jLyGUUeInP3jGKGGLH7KA_MU-62plOnOGEhgc6ocOEOZj8_vtcJm5JmH26RdOf41IX96gxhlxjMjzqiIDGd5KdjMeDq5SHzUb9ll830ahPH0oQvcLp1edN3E12xTaB_CahMRPq8t8f400wfly1-ZkxRG5mc6hCYxiZZinTcYre97GAof_UB769z3OfB2GHqTBx7daCz2EsZ6QHb-60NBEBivBtjBeisj44teSemdRxo
