# Desafio: Análise de Sentimentos com Language Studio no Azure AI

Este guia prático demonstra como utilizar os serviços de Inteligência Artificial do Microsoft Azure para realizar **análise de sentimentos** e extrair informações valiosas de textos. Vamos explorar desde os conceitos básicos de compreensão de linguagem até a aplicação prática usando o **Language Studio**.

---

## 1. Conceitos Fundamentais: Compreensão da Linguagem

Antes de mergulhar na prática, é importante entender como a IA interpreta a linguagem humana. Um comando ou frase é geralmente decomposto em três partes principais:

- **Enunciado:** A frase completa dita ou escrita pelo usuário. (Ex: *"Acenda a luz."*)
- **Entidade:** Objetos ou elementos específicos sobre os quais a ação deve ser executada. (Ex: *"luz"*)
- **Intenção:** O objetivo ou a ação que o usuário deseja realizar. (Ex: *"Acender"*)

![Diagrama de Enunciado, Entidade e Intenção](imagens/linguageColoquial.PNG)

Essa estrutura é a base para que os serviços de IA, como os do Azure, possam entender e responder a solicitações de forma eficaz.

---

## 2. Ecossistema de IA do Azure

O Azure oferece um conjunto robusto de ferramentas para trabalhar com linguagem e fala, centralizadas em dois "estúdios" principais:

- **Azure AI Language Studio:** Interface web para explorar, construir e testar recursos do serviço de **Linguagem do Azure**. É aqui que realizaremos a análise de sentimentos.  
- **Azure AI Speech Studio:** Um portal similar, mas focado em serviços de **fala**, como conversão de texto em fala (síntese) e fala em texto (reconhecimento).

> 🔎 **Observação:** Embora mencionemos o Speech Studio, neste guia o foco será apenas no **Language Studio**.

![Demonstração do Speech Studio para conversão de fala em texto](imagens/falaemTexto.PNG)

---

## 3. Passo a Passo: Criando e Usando o Serviço de Linguagem

Para realizar a análise de sentimentos, precisamos primeiro criar um recurso de IA no portal do Azure e depois usá-lo no **Language Studio**.

---

### Passo 3.1: Criar o Recurso de IA no Portal do Azure

1. Acesse o **[Portal do Azure](https://portal.azure.com/)**.  
2. Na barra de busca ou no menu de serviços, procure por **"Serviços de IA do Azure"**.  
3. Dentro da categoria de "Serviços de IA", localize e clique no serviço de **Idioma (Language Service)**.  

   ![Localizando o serviço de Idioma no Portal do Azure](imagens/idioma.PNG)

4. Clique em **"Criar"** para iniciar a configuração de um novo recurso de Idioma.  
5. Preencha os detalhes necessários:  
   - **Assinatura e Grupo de Recursos:** Escolha os adequados para seu projeto.  
   - **Região:** Selecione a região geográfica mais próxima de você.  
   - **Nome:** Dê um nome exclusivo para o recurso (ex: `MeuServicoDeAnaliseDeTexto`).  
   - **Tipo de preço:** Selecione o `Free F0` (gratuito) para este exercício.  
6. Revise e clique em **"Criar"**. Aguarde a conclusão da implantação.

---

### Passo 3.2: Analisando Sentimentos no Language Studio

Com o recurso criado, agora vamos usá-lo para analisar um texto.

1. Acesse o **[Azure AI Language Studio](https://language.cognitive.azure.com/)**.  
2. A plataforma pode solicitar que você faça login e selecione seu diretório e recurso do Azure. Escolha o recurso de Idioma que você acabou de criar no portal.  
3. Na tela principal do Language Studio, na aba **"Classificar texto"**, selecione a opção **"Analisar sentimento e extrair opiniões"**.  
4. A ferramenta carregará um texto de exemplo. Você pode manter o texto padrão ou colar o seu próprio texto (preferencialmente em inglês, onde os modelos são mais precisos).  
5. Clique no botão **"Executar" (Run)**.

---

### Passo 3.3: Examinando os Resultados

Após a execução, o Language Studio exibirá uma análise detalhada:

- **Sentimento do Documento:** Um resumo geral do sentimento (Positivo, Negativo, Neutro ou Misto), com uma pontuação de confiança para cada categoria.  
- **Análise por Sentença:** O serviço divide o texto em sentenças e analisa o sentimento de cada uma individualmente.  
- **Mineração de Opinião (Opinion Mining):** Identifica **alvos** (substantivos ou tópicos) e os **assuntos** (adjetivos ou opiniões) associados a eles, classificando o sentimento de cada opinião específica.

No exemplo da imagem abaixo, a ferramenta identificou que a opinião sobre o *"hotel"* era negativa devido ao *"serviço ruim"* (*poor service*).

![Resultado da análise de sentimento e mineração de opinião](imagens/analiseSentimento.PNG)

---

## 4. Conclusão e Aplicações Práticas

Com isso, você completou um ciclo de análise de sentimentos, desde a criação do recurso no Azure até a interpretação dos resultados no Language Studio.

O **Azure AI Language Studio** permite extrair insights valiosos de textos não estruturados e pode ser aplicado em diversos cenários:  

- Monitoramento de feedback de clientes.  
- Análise de comentários em redes sociais.  
- Avaliações de produtos e serviços.  
- Suporte ao cliente e chatbots inteligentes.  

Assim, a ferramenta se torna um recurso poderoso para transformar texto em **informações estratégicas**.


---
🧠 Feito com café ☕ por Naty
