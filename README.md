# Vita Ambiental — novo site independente

Site institucional estático, feito em HTML, CSS e JavaScript, como uma nova presença digital separada do WordPress atual. Não depende de tema, plugins ou serviços de conteúdo do site antigo. O logotipo e as cores azul e branca foram preservados.

## Arquivos

- `index.html` — página inicial responsiva e interativa.
- Imagens `.jpg` e `.png` na raiz do repositório.
- `codigo-de-etica-modernizado.html` — proposta editorial do Código de Ética, ainda sujeita à aprovação da empresa e da assessoria jurídica.
- `wordpress-social-area.html` — material auxiliar com blocos sociais traduzidos; não é necessário para executar o novo site.

## Recursos

- Layout adaptável para computador e celular.
- Seletor de português, inglês, espanhol, francês e italiano.
- Menu móvel, filtros de projetos e detalhes expansíveis.
- Animação vetorial na entrada com o logotipo original, movimento da água e mensagem interativa.
- Formulário que prepara uma mensagem e abre o WhatsApp para a pessoa revisar e enviar.
- Links para os canais institucionais e para os artigos usados como fontes.
- Vídeo de obras de água e esgoto em Sud Mennucci, com controles de reprodução.
- Revelação progressiva de seções e contagem animada dos indicadores publicados.
- Validação, feedback e proteção básica contra preenchimento automático em formulários.
- Metadados sociais, dados estruturados e arquivos básicos para indexação e segurança HTTP.

## Conteúdo e fontes

Os textos sobre Jardim São Luiz, Jardim Ângela, hidrômetros inteligentes e Ponte Baixa são resumos dos artigos da Vita, com links para as fontes. Eles identificam as organizações citadas em cada matéria: por exemplo, o artigo de Jardim São Luiz atribui o contrato ao consórcio Vitalux, Stemag e Restor, enquanto os artigos de Jardim Ângela, IoT e Ponte Baixa descrevem iniciativas da Sabesp. O site não apresenta essas ações como execução da Vita quando a fonte não afirma isso.

Os números institucionais de água recuperada e famílias atendidas são divulgados pela Vita; o período de referência ainda precisa ser confirmado. Revise dados, links e autorização de uso das imagens antes da publicação oficial.

## Visualização e publicação

Abra `index.html` diretamente em um navegador ou sirva a pasta em um servidor estático, por exemplo:

```sh
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`. O GitHub Actions publica o conteúdo da raiz no GitHub Pages quando há um push para `main`. O endereço do projeto é `https://mmartinsoliver5-dot.github.io/vita/`. Os links dos artigos são referências externas, não dependências para carregar a página.
