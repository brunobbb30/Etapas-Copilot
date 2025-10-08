
# DIO | Criação Copilot

Repositório para armazenar resumos e instruções sobre a criação de agentes Copilot do curso da [Digital Inovation One](https://www.dio.me/).


Certifique-se de ter uma conta Microsoft 365 antes de seguir os passos abaixo.

## Criação de Ambientes
- Acesse a ADM da [Power Plataform](https://admin.powerplatform.microsoft.com/)
- Gerenciar > Ambientes > Novo
- Crie um repositório do tipo Sand Box (posteriormente este repositório Sand Box será convertido para Desenvolvedor)

## Criação de Soluções
- Acesse o [Power Apps](https://make.powerapps.com/)
- Soluções > Nova Solução

## Criação de Agentes
- Acesse o [Copilot Studio](https://copilotstudio.microsoft.com/)
- Você pode selecionar modelos já prontos ou criar um modelo em branco: Criar > Criar Agente
- Configure o nome do agente, sua descrição e as instruções para o seu funcionamento
- Insira seu agente na Solução criada no tópico anterior
- No canto superior direito, clique em "criar"

    ### Criação de Tópicos para o Agente
    - Na coluna à esquerda, selecione a opção Agentes
    - Entre no agente criado
    - Na barra superior, clique em Tópicos
    - Configure os tópicos necessários para o funcionamento do seu Agente
    ### Funcionamento do Agente
    - Você pode implementar o seu agente apenas baseado em tópicos, ou
    - Você pode utilizar inteligência artificial generativa. Dentro de um tópico criado: adicionar nó > Avançado > Respostas Generativas
    ### Configuração das Respostas Generativas
    - A entrada costuma ser a última mensagem enviada pelo usuário (variável de sistema "Activity Text")
    - Você pode inserir documentos como fonte de dados, ou deixar a fonte de dados padrão do modelo de inteligência artifical utilizado
    - Para refinar ainda mais a resposta generativa, Você pode criar um prompt para o seu funcionamento.

## 🍔 Referências
- [Digital Inovation One](https://www.dio.me/)
