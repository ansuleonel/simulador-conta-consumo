# Conta de Consumo — Calculadora de Água e Energia

Uma aplicação web para estimar e acompanhar o consumo residencial de **água** e **energia elétrica**. O projeto reúne simulação mensal, registros diários de leitura, histórico e recursos para exportar e fazer backup dos dados.

> **Aviso importante:** os valores e as faixas tarifárias são referenciais e servem para simulação. A conta real pode apresentar diferenças por causa de tarifas vigentes, tributos, regras da concessionária, serviços e características da unidade consumidora. Confira sempre a fatura e as informações oficiais da concessionária.

## Como surgiu esta ideia?

Este projeto nasceu de uma necessidade pessoal: eu queria uma maneira prática de acompanhar o consumo de água e energia da minha própria casa, conferir as leituras dos medidores e ter uma estimativa dos valores antes de a conta chegar. Em vez de depender apenas de anotações ou cálculos separados, surgiu a ideia de reunir essas informações em uma ferramenta simples.

O desenvolvimento também virou uma oportunidade de aprendizado. Ao longo do caminho, fui descobrindo como organizar o código, corrigir problemas, usar o **GitHub** para guardar e atualizar os arquivos e o **Netlify** para publicar o simulador na internet.

Compartilho o projeto porque uma solução criada para resolver uma necessidade pessoal talvez também seja útil para outras pessoas. E porque quem está começando — como eu — pode aprender fazendo, errando, pesquisando e melhorando um passo de cada vez. Você não precisa ser especialista para começar uma ideia; pode começar com um problema real e ir evoluindo a solução.

## Para que serve?

O simulador ajuda a acompanhar as leituras dos medidores de água e energia, registrar o consumo ao longo do mês e obter uma estimativa dos valores. É uma ferramenta de apoio para conferência e planejamento doméstico, não substitui a fatura oficial.

## Funcionalidades

### 💧 Água

- Simulação mensal usando as leituras anterior e atual do hidrômetro.
- Seleção da categoria residencial e da tabela tarifária disponível no simulador.
- Opções para considerar cobrança de esgoto e TRCF.
- Registro diário de leituras, acompanhamento do consumo e projeção.
- Histórico de fechamentos mensais.
- Exportação de dados em CSV e recursos de backup/restauração disponíveis na interface.

### ⚡ Energia elétrica

- Simulação mensal usando as leituras anterior e atual do medidor.
- Seleção do perfil tarifário disponível no simulador e da bandeira tarifária.
- Memória de cálculo e visualizações do histórico.
- Registro diário de leituras, acompanhamento do consumo e projeção.
- Histórico de fechamentos mensais.
- Exportação de dados em CSV e recursos de backup/restauração disponíveis na interface.

### Interface

- Abas principais independentes para Água e Energia.
- Sub-abas de **Simulação Mensal** e **Diário do Relógio** em cada módulo.
- Layout adaptável a computadores e celulares.
- Manifesto PWA (`manifest.json`) e ícones para instalação em navegadores compatíveis.

## Tecnologias utilizadas

- HTML, CSS e JavaScript.
- Tailwind CSS, Chart.js e fonte Inter carregados por CDNs externos.
- `localStorage` do navegador para guardar registros e preferências.
- GitHub para versionamento e armazenamento do código-fonte.
- Netlify para publicar o site e atualizar a versão publicada a partir do repositório.

> Como alguns recursos visuais são carregados de CDNs, é necessária conexão com a internet para carregar esses recursos. O manifesto PWA não significa, sozinho, que o aplicativo funcione sem internet: o projeto não inclui service worker/cache offline.

## Como executar no computador

Não é necessário instalar dependências nem executar um processo de compilação.

1. Baixe o projeto ou clone este repositório.
2. Deixe `index.html`, `manifest.json` e os ícones na mesma pasta.
3. Abra `index.html` em um navegador moderno.

Se preferir testar usando um servidor local, abra o terminal na pasta do projeto e execute:

```bash
python -m http.server 8000
```

Depois, acesse <http://localhost:8000>.

## Publicar usando GitHub + Netlify (passo a passo para iniciantes)

Este projeto pode ficar com o código guardado no GitHub e o site publicado pelo Netlify. Depois de conectar os dois serviços, cada atualização enviada à branch configurada no GitHub pode iniciar uma nova publicação automaticamente.

### 1. Criar uma conta e um repositório no GitHub

1. Acesse <https://github.com/> e crie uma conta, caso ainda não tenha.
2. Clique em **New repository** para criar um repositório.
3. Dê um nome fácil de identificar, por exemplo `calculadora-conta-consumo`.
4. Escolha se o repositório será público ou privado.
5. Crie o repositório. Se você já tem os arquivos no computador, pode enviar os arquivos pelo botão **Add file → Upload files**.
6. Envie os arquivos do projeto para a raiz do repositório. O `index.html` deve ficar na raiz, e não escondido dentro de uma pasta extra.
7. Clique em **Commit changes** para salvar o envio.

### 2. Conectar o repositório ao Netlify

1. Acesse <https://www.netlify.com/> e entre ou crie sua conta.
2. No painel do Netlify, escolha a opção para adicionar um novo site/projeto e importar um projeto existente.
3. Selecione **GitHub** como provedor e autorize a conexão, se for solicitado.
4. Escolha o repositório que contém o simulador.
5. Na configuração de publicação, use estes valores para este projeto simples:
   - **Branch to deploy:** a branch principal do seu repositório (normalmente `main`).
   - **Build command:** deixe vazio, pois não há etapa de compilação.
   - **Publish directory:** `.` (a raiz do repositório), onde está o `index.html`.
6. Clique em **Deploy site** / **Deploy**.
7. Aguarde o Netlify concluir a publicação. Ele fornecerá um endereço público terminado em `netlify.app`.

Os nomes dos botões podem mudar um pouco conforme a versão do painel do Netlify, mas procure as opções de importar um projeto existente, conectar ao GitHub e configurar a publicação.

### 3. Como atualizar o site depois

Quando o Netlify estiver conectado ao GitHub, você normalmente não precisa enviar os arquivos manualmente ao Netlify a cada mudança:

1. Edite os arquivos do projeto no seu computador.
2. No GitHub, abra o repositório e envie/substitua os arquivos atualizados usando **Add file → Upload files**; ou faça um `push` se você usa Git no computador.
3. Salve as mudanças com **Commit changes**.
4. O Netlify detectará o novo commit e iniciará uma nova publicação automaticamente.
5. No painel do Netlify, abra o site e confira a área de deploys/publicações para acompanhar o resultado.
6. Abra o endereço `netlify.app` e atualize a página no navegador para conferir a versão nova.

**Dica:** faça uma alteração pequena primeiro, como corrigir uma palavra no README, para confirmar que a conexão GitHub–Netlify está funcionando.

## Dicas úteis para quem está começando

- **Mantenha um backup:** antes de substituir arquivos que já estão funcionando, baixe uma cópia da versão atual.
- **Altere uma coisa por vez:** faça uma mudança pequena, publique e teste. Assim fica mais fácil descobrir o que causou um problema.
- **Confira o deploy:** se a alteração não aparecer no site, verifique no Netlify se a publicação terminou com sucesso e se está usando a branch correta.
- **Confira a pasta de publicação:** para este projeto, o `index.html` fica na raiz; por isso, o diretório de publicação deve apontar para `.`.
- **Não apague arquivos necessários:** mantenha juntos o HTML, o manifesto e os ícones referenciados por ele.
- **Teste no celular e no computador:** confira a navegação, os campos e os cálculos nos dois formatos.
- **Use dados fictícios nos testes:** experimente leituras de exemplo antes de inserir seus dados reais.
- **Guarde seus backups fora do navegador:** exporte os registros periodicamente e salve o arquivo em um local seguro.
- **Não compartilhe informações pessoais:** evite publicar faturas, endereço, número de instalação ou outros dados particulares em repositórios públicos ou chamados de suporte.

## Solução de problemas

| Problema | O que conferir |
|---|---|
| O site abre em branco ou mostra erro | Confira se `index.html` está na raiz e se o deploy terminou sem erro. Abra as ferramentas do desenvolvedor do navegador e verifique o Console. |
| A atualização não aparece | Confira se o commit foi enviado à branch conectada e se o Netlify concluiu um novo deploy. Tente atualizar a página sem usar o cache. |
| O Netlify não encontra a página | Verifique se o diretório de publicação é `.` e se o arquivo se chama exatamente `index.html`. |
| Ícones ou manifesto não carregam | Confira se `manifest.json` e os arquivos de ícone estão na mesma estrutura de pastas indicada no manifesto. |
| Os registros desapareceram | Os dados ficam no armazenamento local do navegador. Verifique se está usando o mesmo navegador/dispositivo e restaure um backup, se tiver. |
| Os dados não aparecem em outro dispositivo | Isso é esperado: o projeto não possui conta de usuário nem sincronização com servidor. Use exportação e restauração de backup. |

## Armazenamento e privacidade

Os registros e preferências são armazenados no `localStorage` do navegador. O projeto não possui servidor ou banco de dados próprio e não sincroniza automaticamente os dados entre dispositivos ou navegadores.

Isso significa que:

- Os dados ficam associados ao navegador e ao dispositivo em que foram registrados.
- Limpar os dados do site/navegador pode apagar os registros.
- Publicar o projeto no GitHub ou no Netlify não envia os registros pessoais para esses serviços: o código publicado é separado dos dados locais de cada visitante.
- Use as opções de backup da aplicação para exportar e restaurar seus registros.

## Estrutura dos arquivos

```text
.
├── index.html          # Aplicação e lógica de cálculo
├── manifest.json       # Metadados da aplicação web instalável
├── icon-192.png        # Ícone PWA de 192 × 192
├── icon-512.png        # Ícone PWA de 512 × 512
└── icon-original.webp  # Imagem auxiliar, se mantida no projeto
```

## Uma mensagem para quem também está começando

Se você chegou até aqui e está aprendendo a criar ou publicar seu primeiro projeto, espero que este repositório mostre que é possível começar aos poucos. Eu também parti de uma necessidade do dia a dia e fui aprendendo enquanto tentava resolvê-la.

Não tenha vergonha de fazer perguntas, consultar tutoriais ou precisar corrigir algo mais de uma vez. Faça cópias de segurança, teste pequenas mudanças e comemore cada etapa concluída. O importante é entender o que está construindo e continuar aprendendo.

## Contribuições e melhorias

Sugestões, relatos de erro e melhorias são bem-vindos. Este projeto pode evoluir com a experiência de quem o utiliza e com contribuições de outras pessoas. Se você está começando, uma boa forma de contribuir é:

1. Descrever o que tentou fazer.
2. Informar o que esperava que acontecesse e o que aconteceu de verdade.
3. Evitar incluir dados pessoais ou cópias de faturas.
4. Se possível, explicar os passos para reproduzir o problema e o navegador utilizado.

Antes de propor alterações em tarifas ou fórmulas, consulte as informações oficiais da concessionária e indique a fonte e a data de referência. Isso ajuda a manter os cálculos transparentes.

## Licença

Nenhuma licença de uso foi especificada neste projeto. Se quiser permitir que outras pessoas reutilizem, copiem ou modifiquem o código, escolha e adicione uma licença (por exemplo, MIT), confirmando antes que você tem os direitos sobre todo o código e os recursos incluídos.
