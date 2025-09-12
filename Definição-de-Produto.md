# Definição do Produto

## 1. Introdução

A definição do produto é uma etapa essencial no processo de Engenharia de Software, pois estabelece os limites, objetivos e funcionalidades principais de um sistema antes de seu desenvolvimento. Segundo Sommerville (2011), a especificação clara de requisitos é fundamental para alinhar expectativas, reduzir ambiguidades e garantir que o sistema atenda às necessidades dos usuários.

O produto IA Dvogado é definido como uma plataforma de tradução e simplificação de documentos jurídicos por meio de Inteligência Artificial, com interface acessível via WhatsApp e, futuramente, aplicativo próprio. Seu propósito é democratizar o acesso à justiça e facilitar o entendimento de processos judiciais pela população em geral.


## 2. Objetivo do Produto

* Proporcionar a tradução de documentos jurídicos para linguagem clara, acessível e compreensível.
* Disponibilizar o conteúdo em múltiplos formatos (texto e áudio), ampliando a inclusão.
* Reduzir as barreiras de comunicação entre cidadãos e o sistema de justiça.
* Oferecer suporte complementar à Defensoria Pública e ONGs que atuam em prol da cidadania.


## 3. Escopo do Produto

De acordo com Pressman (2016), o escopo deve delimitar os serviços fornecidos e suas restrições. O escopo do IA Dvogado contempla:

* **Entradas:** número de processo, upload de documento (PDF, imagem ou texto).
* **Processamento:**

  * Extração de texto por OCR.
  * Simplificação jurídica com uso de modelos de linguagem (LLMs).
  * Síntese de voz para geração de áudios explicativos.
* **Saídas:**

  * Explicação textual estruturada em blocos: *O que aconteceu*, *O que significa*, *O que fazer agora*.
  * Explicação em formato de áudio enviado ao usuário no WhatsApp.

Não estão contemplados na versão inicial:

* Consultoria jurídica personalizada.
* Elaboração de petições ou peças jurídicas.
* Representação legal em processos.


## 4. Funcionalidades Principais

1. **Tradução Jurídica Simplificada:** converter linguagem técnica em explicações acessíveis.
2. **Explicação Estruturada:** organização das informações em formato lógico e sequencial.
3. **Acessibilidade:** fornecimento de respostas em texto e áudio.
4. **Alertas Automáticos:** notificação ao usuário sobre novos andamentos processuais.
5. **Segurança e Ética:** anonimização de dados, respeito à LGPD e inclusão de disclaimers obrigatórios.


## 5. Restrições

* **Legais:** o sistema não pode exercer advocacia, devendo atuar estritamente como tradutor popular.
* **Técnicas:** dependência de APIs externas (tribunais, serviços de TTS/LLM).
* **Operacionais:** necessidade de conectividade mínima para uso do WhatsApp.
* **De privacidade:** obrigatoriedade de exclusão periódica de dados conforme LGPD.


## 6. Premissas de Qualidade

Conforme Sommerville (2011), requisitos não funcionais são tão críticos quanto os funcionais. As principais premissas de qualidade do produto são:

* **Usabilidade:** respostas claras em menos de dois minutos.
* **Acessibilidade:** suporte a texto e áudio em linguagem simples.
* **Confiabilidade:** funcionamento contínuo, com taxa de erro de processamento inferior a 5%.
* **Segurança:** armazenamento criptografado e descarte automático de dados.
* **Escalabilidade:** capacidade de atender centenas de processos simultaneamente.


## 7. Justificativa Social

A definição do produto reflete o compromisso em atender ODS 10 (Redução das Desigualdades) e ODS 16 (Paz, Justiça e Instituições Eficazes), promovendo cidadania digital e equidade no acesso à informação.


## Referências

* PRESSMAN, R. S. *Engenharia de Software: uma abordagem profissional.* 8ª edição. McGraw Hill, 2016.
* SOMMERVILLE, I. *Engenharia de Software.* 9ª edição. Pearson, 2011.
* IEEE Std 830-1998. *IEEE Recommended Practice for Software Requirements Specifications.* IEEE Computer Society, 1998.
