Conta de Consumo — Calculadora de Água e Energia
Aplicação web para simular e acompanhar o consumo residencial de água e energia elétrica, com modos de leitura mensal e registros diários.
> **Atenção:** os valores e as faixas tarifárias são referenciais e servem para simulação. O resultado pode ser diferente da fatura emitida pela concessionária, que pode incluir regras, tributos, tarifas, serviços e atualizações não contemplados nesta ferramenta. Confira sempre a conta oficial.
Funcionalidades
Água
Simulação mensal a partir das leituras anterior e atual do hidrômetro.
Seleção de categoria residencial e tabela tarifária disponível no simulador.
Opções para considerar cobrança de esgoto e TRCF.
Registro diário de leituras, com acompanhamento do consumo e projeção.
Histórico de fechamentos mensais.
Exportação de dados em CSV e recursos de backup/restauração disponíveis na interface.
Energia elétrica
Simulação mensal a partir das leituras anterior e atual do medidor.
Seleção do perfil tarifário disponível no simulador e da bandeira tarifária.
Detalhamento/memória de cálculo e visualizações de histórico.
Registro diário de leituras, com acompanhamento do consumo e projeção.
Histórico de fechamentos mensais.
Exportação de dados em CSV e recursos de backup/restauração disponíveis na interface.
Navegação e interface
Abas independentes para Água e Energia.
Sub-abas de Simulação Mensal e Diário do Relógio em cada módulo.
Layout responsivo para computadores e dispositivos móveis.
Manifesto PWA (`manifest.json`) e ícones para instalação em navegadores compatíveis.
Como executar
Não é necessário instalar dependências ou compilar o projeto.
Baixe ou clone este repositório.
Mantenha `index.html`, `manifest.json` e os ícones na mesma pasta.
Abra `index.html` em um navegador moderno.
Para testar com um servidor local, na pasta do projeto execute:
```bash
python -m http.server 8000
```
Depois acesse http://localhost:8000.
A página carrega Tailwind CSS, Chart.js e a fonte Inter por CDNs externos. Portanto, a conexão com a internet é necessária para carregar esses recursos. O manifesto PWA, por si só, não garante funcionamento offline; este projeto não inclui service worker/cache offline.
Publicar no GitHub Pages
Crie um repositório no GitHub.
Envie para a raiz do repositório os arquivos `index.html`, `manifest.json`, `icon-192.png` e `icon-512.png`.
Abra Settings → Pages no repositório.
Em Build and deployment, selecione Deploy from a branch.
Escolha a branch principal (por exemplo, `main`) e a pasta `/ (root)`; salve.
Aguarde a publicação e abra o endereço informado pelo GitHub Pages.
Se preferir, envie também `icon-original.webp`; ele é um arquivo auxiliar e não é necessário para o funcionamento básico da página.
Armazenamento e privacidade
Os registros e preferências são armazenados no armazenamento local (`localStorage`) do navegador. Não há servidor ou banco de dados próprio neste projeto. Os dados não são sincronizados automaticamente entre dispositivos ou navegadores. Use as opções de backup da aplicação para guardar uma cópia e restaurá-la quando necessário.
Limpar os dados do site/navegador pode apagar os registros salvos localmente. Faça backups periódicos.
Estrutura dos arquivos
```text
.
├── index.html       # Aplicação e lógica de cálculo
├── manifest.json    # Metadados da aplicação web instalável
├── icon-192.png     # Ícone PWA 192 × 192
├── icon-512.png     # Ícone PWA 512 × 512
└── icon-original.webp # Imagem auxiliar
```
Observações
A aplicação é uma ferramenta de apoio e estimativa, não substitui a fatura nem os canais oficiais das concessionárias.
Antes de usar os resultados para decisões financeiras, confira a vigência e os valores das tarifas aplicáveis à sua unidade consumidora.
Os dados ficam no navegador utilizado; publicar o projeto no GitHub Pages não transfere automaticamente os registros existentes.
Licença
Nenhuma licença de uso foi especificada neste repositório. Se você pretende permitir reutilização, cópia ou modificação por terceiros, escolha e adicione uma licença (por exemplo, MIT) após confirmar que tem os direitos sobre todo o código e os recursos incluídos.
