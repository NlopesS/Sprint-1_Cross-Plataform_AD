🌱 Nome do Projeto: Motiva Vegia
Solução Mobile de Gestão Preditiva e Monitoramento de Vegetação

👥 Integrantes

João Victor Alves de Abreu

Rodrigo Kenshin Viana Matayoshi

Luiz Henrique Barbosa Dias

Nathan Lopes Silva

🚨 O Problema Escolhido
O crescimento desordenado da vegetação nas faixas de domínio das rodovias gera riscos à segurança (ocultação de placas, invasão de pista, risco de incêndios) e pode resultar em pesadas multas regulatórias (ARTESP e ANTT). O problema central que atacamos é a ineficiência na priorização de roçadas e na comprovação da execução do serviço, que hoje depende de vistorias manuais demoradas e planilhas descentralizadas.

🎯 A Persona Principal


💡 A Proposta de Solução
O Motiva Vegia é um aplicativo mobile voltado para os operadores e supervisores de campo. Ele atua como a "ponta de lança" do nosso sistema inteligente (que usa satélites para rastrear a via).
O app recebe alertas do backend preditivo e organiza uma Fila Priorizada de Roçada baseada no risco daquele trecho. Em campo, o operador utiliza o app para visualizar o mapa de calor da vegetação, navegar até o ponto e registrar evidências fotográficas (antes e depois do corte) de forma georreferenciada. O app funciona offline na rodovia e sincroniza os dados com a nuvem (Azure/GCP) assim que recupera o sinal, gerando relatórios automáticos de conformidade.

🛠️ Stack Tecnológica & Justificativas
Mobile (Frontend): React Native + Expo. Justificativa: Permite o desenvolvimento ágil e multiplataforma (iOS e Android), aproveitando o conhecimento prévio da equipe em ReactJS. O Expo facilita o acesso a recursos nativos (câmera, GPS) sem configurações complexas.

Navegação e Mapas: react-navigation, react-native-maps e expo-location. Justificativa: Essencial para plotar os trechos críticos no mapa e guiar o operador pelo KM correto da rodovia.

Armazenamento Offline: AsyncStorage. Justificativa: Rodovias possuem "sombras" de conectividade. O app precisa salvar fotos e status das tarefas localmente e sincronizar depois.

Integração Backend (APIs): O app consumirá o backend em Python (com Geopandas para dados espaciais e integração com as APIs de Satélite/Clima) hospedado em cloud (Azure/Google).
