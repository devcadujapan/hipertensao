# ❤️ Minha Pressão

Aplicativo web simples para **registrar e acompanhar a pressão arterial** direto no celular. Feito em HTML, CSS e JavaScript puro, sem dependências, sem servidor e sem cadastro. Funciona como PWA: pode ser instalado na tela inicial e usado offline.

## Funcionalidades

- Registro de pressão **sistólica** e **diastólica**, **pulso** (opcional), data, hora e observações
- Data e hora preenchidas automaticamente com o horário atual (editáveis)
- Classificação automática de cada medição, com cores
- Histórico com a última medição, média das últimas 7 e total de registros
- Exclusão de registros
- Exportação para **Excel (CSV)**
- Design colorido e moderno, pensado para a tela do smartphone
- Instalável e funcional offline (PWA)

## Classificação

Baseada nos limites da diretriz AHA/ACC (valores em mmHg):

| Classificação        | Critério                          |
|----------------------|-----------------------------------|
| Pressão baixa        | sistólica < 90 ou diastólica < 60 |
| Normal               | sistólica < 120 e diastólica < 80 |
| Pressão elevada      | sistólica de 120 a 129 e diastólica < 80 |
| Hipertensão grau 1   | sistólica de 130 a 139 ou diastólica de 80 a 89 |
| Hipertensão grau 2   | sistólica ≥ 140 ou diastólica ≥ 90 |
| Crise hipertensiva   | sistólica > 180 ou diastólica > 120 |

> ⚠️ **Aviso:** este app é apenas um registro pessoal. A classificação é informativa e **não substitui a avaliação de um médico**. Em caso de valores muito altos ou sintomas, procure atendimento médico.

## Estrutura do projeto

```
/
├── index.html      # App completo (interface, estilos e lógica)
├── manifest.json   # Configuração para instalar como app (PWA)
├── sw.js           # Service worker (cache para uso offline)
├── icon.svg        # Ícone do app
└── README.md       # Este arquivo
```

## Como hospedar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `pressao`).
2. Envie os arquivos `index.html`, `manifest.json`, `sw.js` e `icon.svg` para a **raiz** do repositório.
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
5. Aguarde alguns minutos. O app ficará disponível em:

```
https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
```

## Como instalar no celular

- **Android (Chrome):** abra o endereço do app, toque no menu ⋮ e escolha **Adicionar à tela inicial** (ou **Instalar app**).
- **iPhone (Safari):** abra o endereço do app, toque em **Compartilhar** e escolha **Adicionar à Tela de Início**.

## Onde ficam os dados

Os registros são salvos **apenas no navegador do seu aparelho** (`localStorage`). Nada é enviado para a internet.

Isso significa que:

- os dados **não são sincronizados** entre aparelhos;
- limpar os dados do navegador **apaga o histórico**;
- vale **exportar o CSV** de vez em quando como backup.

## Exportação para Excel

Na aba **Histórico**, toque em **Exportar para Excel (CSV)**. O arquivo usa `;` como separador e codificação UTF-8, e abre normalmente no Excel e no Google Planilhas. Colunas: Data, Hora, Sistólica, Diastólica, Pulso, Classificação e Observações.

## Atualizando o app

Depois de substituir os arquivos no GitHub, o celular pode continuar mostrando a versão antiga por causa do cache offline. Feche o app e abra de novo (às vezes duas vezes) para carregar a nova versão. Se fizer mudanças grandes, altere o nome do cache em `sw.js` (por exemplo, de `pressao-v1` para `pressao-v2`) para forçar a atualização.

## Tecnologias

- HTML5, CSS3 e JavaScript (sem frameworks)
- localStorage para armazenamento
- Service Worker e Web App Manifest (PWA)
