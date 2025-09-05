## Requisitos Funcionais

| **ID** | **Descrição**                                                                                     | **Prioridade** | **Categoria**            |
| ------ | ------------------------------------------------------------------------------------------------- | -------------- | ------------------------ |
| RF01   | Receber documentos (PDF, imagem, texto) e gerar explicação simplificada.                          | Alta           | Funcionalidade principal |
| RF02   | Estruturar explicações em três blocos: *O que aconteceu*, *O que significa*, *O que fazer agora*. | Alta           | Experiência do usuário   |
| RF03   | Permitir consulta por número de processo.                                                         | Alta           | Entrada de dados         |
| RF04   | Retornar conteúdo em formato textual no canal de interação.                                       | Alta           | Saída                    |
| RF05   | Gerar resposta opcional em formato de áudio (TTS).                                                | Alta           | Acessibilidade           |
| RF06   | Notificar automaticamente o usuário sobre novos andamentos.                                       | Média          | Usabilidade              |
| RF07   | Suporte inicial no WhatsApp, expansível para PWA/mobile.                                          | Média          | Multicanalidade          |
| RF08   | Registrar logs de uso, erros e tempo de resposta.                                                 | Alta           | Monitoramento            |
| RF09   | Incluir disclaimers legais em todas as respostas.                                                 | Alta           | Ética/Compliance         |
| RF10   | Oferecer autenticação mínima (telefone ou conta) para acompanhamento contínuo.                    | Média          | Segurança                |
| RF11   | Permitir configuração de preferências (texto, áudio ou ambos).                                    | Média          | Personalização           |
| RF12   | Disponibilizar histórico de consultas armazenado por período definido.                            | Média          | Usabilidade              |
| RF13   | Suporte a múltiplas jurisdições (TJ, TRTs, INSS, etc.).                                           | Alta           | Escalabilidade funcional |
| RF14   | Permitir exportação das explicações em PDF ou texto.                                              | Baixa          | Funcionalidade extra     |
| RF15   | Oferecer painel para ONGs/Defensorias acompanharem múltiplos usuários.                            | Média          | Integração institucional |

 

## Requisitos Não Funcionais

| **ID** | **Descrição**                                                                     | **Prioridade** | **Categoria**               |
| ------ | --------------------------------------------------------------------------------- | -------------- | --------------------------- |
| RNF01  | Respostas devem ser compreensíveis a cidadãos com escolaridade média ou inferior. | Alta           | Usabilidade                 |
| RNF02  | Tempo máximo de resposta: 2 minutos.                                              | Alta           | Desempenho                  |
| RNF03  | Oferecer suporte a áudio e design responsivo para acessibilidade.                 | Alta           | Acessibilidade              |
| RNF04  | Acurácia mínima das traduções simplificadas: ≥ 90%.                               | Alta           | Confiabilidade              |
| RNF05  | Suportar múltiplos usuários simultâneos sem degradação perceptível.               | Alta           | Escalabilidade              |
| RNF06  | Criptografia em repouso e em trânsito; exclusão periódica de dados.               | Alta           | Segurança                   |
| RNF07  | Implantável em diferentes nuvens (Railway, Digital Ocean, AWS).                   | Média          | Portabilidade               |
| RNF08  | Compatibilidade com navegadores modernos e Android/iOS.                           | Média          | Compatibilidade             |
| RNF09  | Código modular, documentado e testado (PEP8, docstrings, testes unitários).       | Alta           | Manutenibilidade            |
| RNF10  | Disponibilidade mínima de 99% ao mês.                                             | Alta           | Confiabilidade              |
| RNF11  | Registro de acessos e operações para auditoria.                                   | Média          | Auditabilidade              |
| RNF12  | Suporte futuro para múltiplos idiomas (internacionalização).                      | Baixa          | Evolução                    |
| RNF13  | Uso preferencial de serviços open source e infraestrutura de baixo custo.         | Média          | Sustentabilidade financeira |
| RNF14  | Reforço constante de disclaimers para conformidade legal (OAB, LGPD).             | Alta           | Ética/Compliance            |

 

## Restrições

| **ID** | **Descrição**                                                  | **Prioridade** | **Categoria** |
| ------ | -------------------------------------------------------------- | -------------- | ------------- |
| RE01   | O sistema não pode elaborar petições ou peças jurídicas.       | Alta           | Legal         |
| RE02   | O sistema não pode emitir parecer jurídico personalizado.      | Alta           | Legal         |
| RE03   | Dados devem seguir integralmente a LGPD.                       | Alta           | Conformidade  |
| RE04   | A infraestrutura inicial deve operar em modelo de baixo custo. | Média          | Operacional   |

 