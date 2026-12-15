# Backend Java · Microsserviços e integrações

Aqui reúno projetos de **APIs REST com Spring Boot** e **inteligência artificial aplicada ao atendimento**. Dois exemplos mostram como transformar regras de negócio em código testável. No GAIA, o tipo de empresa determina os módulos que ela recebe. No assistente de loja, o catálogo determina os preços que podem aparecer na resposta.

## [GAIA · API de gestão de empresas](https://github.com/JacksonDenis/gaia-tenant-api)

Como habilitar uma agenda para uma barbearia e pedidos para um delivery usando a mesma API? O serviço define os módulos iniciais de cada empresa e permite consultar e atualizar o cadastro. A demonstração roda em memória ou com PostgreSQL.

**Java 21 · Spring Boot · OpenAPI · JPA · Flyway**  
[Contrato da API](https://github.com/JacksonDenis/gaia-tenant-api/blob/main/src/main/resources/openapi/tenant-api.yaml) · [Regras de negócio](https://github.com/JacksonDenis/gaia-tenant-api/blob/main/src/main/java/br/com/gaia/tenant/application/service/TenantService.java) · [Testes de integração](https://github.com/JacksonDenis/gaia-tenant-api/tree/main/src/test/java/br/com/gaia/tenant/interfaces/api)

## [Empório da Música · Assistente com IA generativa](https://github.com/JacksonDenis/AI-Artefact)

O assistente consulta um catálogo e as políticas da loja para responder a perguntas sobre preço, estoque e formas de pagamento. O modelo escolhe as ferramentas e o código valida os resultados antes de apresentar os valores ao cliente. O projeto inclui um modo offline com dados sintéticos.

**Python · OpenAI · Streamlit · pytest**  
[Arquitetura](https://github.com/JacksonDenis/AI-Artefact/blob/main/docs/ARCHITECTURE.md) · [Conversas de exemplo](https://github.com/JacksonDenis/AI-Artefact/blob/main/CONVERSATION_EXAMPLES.md) · [Testes do agente](https://github.com/JacksonDenis/AI-Artefact/blob/main/tests/test_agent.py)

## Outros trabalhos

| Projeto | O que explorar |
| --- | --- |
| [API de estoque](https://github.com/JacksonDenis/TestesUnitariosJAVA) | Estudo guiado da DIO com JUnit e Mockito. Os testes cobrem cadastro duplicado, item inexistente e limite de estoque. |
| [Festa da Árvore](https://github.com/JacksonDenis/festa_da_arvore_LP) | Página de evento com formulário, servidor Node.js, testes automatizados e implantação com Docker. |

## Estudos

Os exercícios de cursos e projetos de aprendizado estão organizados em [Java](https://github.com/JacksonDenis/java-estudos), [Angular](https://github.com/JacksonDenis/angular-estudos) e [fundamentos da web](https://github.com/JacksonDenis/web-fundamentos).
