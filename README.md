<div align="center">

<img src="docs/telas/icone.png" width="96" alt="Ícone do SIGERSAN (DRE)">

# SIGERSAN (DRE)

**Programa desktop de dimensionamento de fossa séptica, filtro anaeróbio, sumidouro e caixa de gordura, com memorial, quantitativos e desenhos.**

</div>

<div align="justify">

## 1 O QUE É

O SIGERSAN, distribuído neste repositório com o nome DRE (antigo Dimensionamento de Fossa), é um aplicativo desktop para Windows destinado a projetistas de sistemas individuais de tratamento de esgoto. O programa dimensiona o tanque séptico, o filtro anaeróbio, o sumidouro e a caixa de gordura segundo a ABNT NBR 7229, a NBR 13969, a NBR 17076 e a NBR 8160, e produz a memória de cálculo, os quantitativos, o custo estimado e os desenhos técnicos.

O problema resolvido é a elaboração manual e demorada do memorial e das pranchas de pequenos sistemas de esgotamento. O programa compara as dimensões mínimas calculadas com as adotadas, verifica distâncias mínimas e esforços do sumidouro e entrega o material pronto para o projeto.

## 2 O QUE FAZ

- **Dados de entrada**: identificação da obra, até quatro contribuições, parâmetros da norma (período de detenção, taxa de acumulação de lodo, taxa de aplicação) e levantamento de cotas.
- **Dimensionamento**: calcula fossa séptica, filtro anaeróbio e sumidouro e, quando ativada, a caixa de gordura exigida pela NBR 8160.
- **Verificações**: confere as distâncias mínimas de campo da NBR 7229, a profundidade útil por faixa de volume e o desnível mínimo entre módulos.
- **Memória de cálculo e memorial**: apresenta o cálculo passo a passo com a fonte normativa e o resumo que compara valores mínimos e adotados, com gráfico de vazão de projeto e capacidade de infiltração; gera o memorial em PDF.
- **Quantitativos e custo**: soma os materiais dos três módulos (escavação, brita, argamassa, impermeabilização, tubos e conexões), aplica os custos unitários informados e exporta os quantitativos em CSV.
- **Desenhos técnicos**: vistas 3D, plantas e cortes cotados de cada módulo, planta de locação em escala, perfil longitudinal do tratamento e legenda nas convenções da NBR 6492 e da NBR 8402; exporta as pranchas em SVG e oferece prévia para PDF.
- **Empuxo e esforços do sumidouro**: esquema da pressão externa e da resultante e diagramas de pressão, cortante e momento por parede, para uma faixa de 1 m em balanço.
- **Armaduras**: parâmetros de armadura, verificações da NBR 6118, detalhamento do aço CA-50 por elemento, representação gráfica das armaduras e tabela de bitolas.
- **Projeto em arquivo**: salva e abre todos os dados do projeto em arquivo, e oferece busca de seções e comandos por Ctrl+K.
- **Manual de normas**: consulta das normas técnicas utilizadas.

## 3 TELAS

<p align="center"><b>Figura 1 – Tela inicial</b></p>
<p align="center"><img src="docs/telas/01-tela-inicial.png" width="900" alt="Tela inicial"></p>
<p align="center"><sub>Fonte: captura de tela do SIGERSAN (DRE) (2026).</sub></p>

## 4 COMO INSTALAR

Baixe o instalador `DRE-<versão>-Windows-x64.exe` na página de *Releases* deste repositório e execute-o; o instalador copia o programa e cria o atalho na Área de Trabalho. O programa também é instalado e atualizado pelo SIGERALL (aba APPS, cartão "SIGERSAN"), que acompanha os releases deste repositório.

## 5 COMO USAR

1. Abra o programa e preencha a identificação da obra e as contribuições.
2. Confira os parâmetros da norma, as cotas, a geometria e as interligações; ative a caixa de gordura, se houver.
3. Informe as verificações de distância mínima e os custos unitários.
4. Consulte o resumo do dimensionamento e a memória de cálculo.
5. Revise os desenhos técnicos, o empuxo do sumidouro e as armaduras.
6. Gere o memorial em PDF, exporte as pranchas em SVG e os quantitativos em CSV e salve o projeto.

## 6 DADOS E SEGURANÇA

O programa funciona sem internet: o motor de cálculo vem embutido. Os projetos são gravados em arquivos JSON na pasta escolhida pelo usuário (botões Salvar e Abrir projeto); a cópia de segurança consiste em guardar esses arquivos. Nenhum dado é enviado a servidor externo.

Os desenhos são esquemáticos. Os valores de momento e cortante podem ser informados a partir do modelo estrutural do projeto.

## 7 DESENVOLVIMENTO

Tecnologias: Electron 31.7.7, HTML, CSS e JavaScript (`Dimensionamento de Fossa 6.0/resources/app`), Three.js para as vistas 3D e um motor numérico em Rust compilado para WebAssembly (`motor-rust/`), responsável pelas rotinas de empuxo, esforços da faixa, área de infiltração, desníveis e parcelas de volume.

Execução a partir do código-fonte (Node.js e npm instalados, PowerShell na raiz do repositório):

```powershell
Set-Location 'Dimensionamento de Fossa 6.0/resources/app'
npm test
npx --yes electron@31.7.7 .
```

Recompilação do motor em Rust (na raiz do repositório):

```powershell
rustup target add wasm32-unknown-unknown
cargo test --manifest-path motor-rust/Cargo.toml
node motor-rust/gerar-wasm.cjs
```

O arquivo gerado em `resources/app/js/motor-rust.js` é usado pela interface e pelos testes de cálculo. Os arquivos JSON de projeto mantêm o mesmo formato.

Geração do instalador para Windows x64:

1. Extraia a distribuição oficial Electron 31.7.7 para Windows x64 na pasta `Dimensionamento de Fossa 6.0`, preservando os arquivos do repositório em `resources/app`.
2. Renomeie `electron.exe` para `Dimensionamento de Fossa 6.0.exe`; esse nome é usado pelo instalador para atualizar instalações existentes.
3. Execute `./instalador/Gerar-Instalador.ps1` na raiz do repositório. O script usa o compilador do .NET Framework do Windows e gera um instalador gráfico com os arquivos do aplicativo incluídos.

Créditos: o painel adapta a navegação lateral, a trilha de seção e a busca por comandos do [Next Shadcn Dashboard Starter](https://github.com/Kiranism/next-shadcn-dashboard-starter). O Three.js está incluído no código, com sua licença em `resources/app/js/vendor`.

</div>

---

<div align="center"><sub>Família SIGER — abre e atualiza pelo SIGERALL.</sub></div>
