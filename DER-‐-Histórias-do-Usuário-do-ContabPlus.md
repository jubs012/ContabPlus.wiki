``` mermaid
erDiagram
    %% ENTIDADES (ATOres e FUNCIONALIDADES)
    CLIENTE ||--o{ SERVICOS : "Visualiza"
    CLIENTE ||--o{ CONTATO : "Usa"
    CLIENTE ||--o{ LOCALIZACAO : "Consulta"
    CLIENTE ||--o{ DEPOIMENTOS : "Confia"
    CLIENTE ||--o{ MATERIAIS : "Baixa"
    CLIENTE ||--o{ BLOG : "Lê"

    %% ENTIDADES PRINCIPAIS
    CLIENTE {
        string nome "Ator: Cliente/Visitante"
        string necessidades "Busca serviços contábeis"
    }

    SERVICOS {
        string titulo "Página de Serviços"
        string itens "Contabilidade Fiscal, Assessoria Financeira, Planejamento Tributário, Informações Jurídicas, Tecnologia, Segurança do Trabalho"
    }

    CONTATO {
        string formulario "Formulário de Mensagem"
        string whatsapp "Botão WhatsApp"
        string instagram "Botão Instagram"
    }

    LOCALIZACAO {
        string mapa "Google Maps"
        string endereco "Endereço físico"
    }

    DEPOIMENTOS {
        string clientes "Depoimentos reais"
        string fotos "Credibilidade"
    }

    MATERIAIS {
        string ebook "E-book gratuito"
        string formulario "Captação de e-mail"
    }

    BLOG {
        string posts "Artigos sobre contabilidade"
    }

    %% RELACIONAMENTOS (Histórias)
    CLIENTE }|..|{ SERVICOS : "US001 - Como cliente, quero ver serviços"
    CLIENTE }|..|{ CONTATO : "US002 - Quero enviar mensagem\nUS003 - Botão WhatsApp"
    CLIENTE }|..|{ LOCALIZACAO : "US004 - Encontrar escritório"
    CLIENTE }|..|{ DEPOIMENTOS : "US005 - Ler depoimentos"
    CLIENTE }|..|{ MATERIAIS : "US006 - Baixar e-book"
    CLIENTE }|..|{ BLOG : "US007 - Acessar blog" 
``` 

# Esse foi o codigo usado para criação dessas tabelas:


` erDiagram`
    `%% ENTIDADES (ATOres e FUNCIONALIDADES)`
    `CLIENTE ||--o{ SERVICOS : "Visualiza"`
    `CLIENTE ||--o{ CONTATO : "Usa"`
    `CLIENTE ||--o{ LOCALIZACAO : "Consulta"`
    `CLIENTE ||--o{ DEPOIMENTOS : "Confia"`
    `CLIENTE ||--o{ MATERIAIS : "Baixa"`
    `CLIENTE ||--o{ BLOG : "Lê"`

    `%% ENTIDADES PRINCIPAIS`
    `CLIENTE {`
        `string nome "Ator: Cliente/Visitante"`
        `string necessidades "Busca serviços contábeis"`
    `}`

    `SERVICOS {`
        `string titulo "Página de Serviços"`
        `string itens "Contabilidade Fiscal, Assessoria Financeira, Planejamento Tributário, Informações Jurídicas, Tecnologia, Segurança do Trabalho"`
    `}`

    `CONTATO {`
        `string formulario "Formulário de Mensagem"`
        `string whatsapp "Botão WhatsApp"`
        `string instagram "Botão Instagram"`
    `}`

    `LOCALIZACAO {`
        `string mapa "Google Maps"`
        `string endereco "Endereço físico"`
    `}`

    `DEPOIMENTOS {`
        `string clientes "Depoimentos reais"`
        `string fotos "Credibilidade"`
    `}`

    `MATERIAIS {`
        `string ebook "E-book gratuito"`
        `string formulario "Captação de e-mail"`
    `}`

    `BLOG {`
        `string posts "Artigos sobre contabilidade"`
    `}`

    `%% RELACIONAMENTOS (Histórias)`
    `CLIENTE }|..|{ SERVICOS : "US001 - Como cliente, quero ver serviços"`
    `CLIENTE }|..|{ CONTATO : "US002 - Quero enviar mensagem\nUS003 - Botão WhatsApp"`
    `CLIENTE }|..|{ LOCALIZACAO : "US004 - Encontrar escritório"`
    `CLIENTE }|..|{ DEPOIMENTOS : "US005 - Ler depoimentos"`
    `CLIENTE }|..|{ MATERIAIS : "US006 - Baixar e-book"`
    `CLIENTE }|..|{ BLOG : "US007 - Acessar blog"`