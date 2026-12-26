# Kenji e Duda: Plataforma Digital de Casamento

![Tela inicial do site do casamento de Kenji e Duda](https://s0.wp.com/mshots/v1/https%3A%2F%2Fkenjieduda.com.br%2F?w=1200)

Site de casamento desenvolvido com HTML, CSS e JavaScript puro.

**Site ao vivo:** https://kenjieduda.com.br

## Funcionalidades

- Contagem regressiva para o casamento
- Programação do evento e informações dos locais, com mapa
- Confirmação de presença (RSVP) com Firebase Auth e Realtime Database
- Lista de presentes com reserva e pagamento via Pix, com Firebase Auth e Realtime Database
- Painel dos noivos para acompanhar confirmações e presentes
- Galeria de fotos
- Perguntas frequentes

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Firebase Auth
- Firebase Realtime Database, usado no RSVP e na lista de presentes
- GitHub Pages com domínio próprio

## Como rodar

Este é um projeto estático, sem etapa de build.

1. Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/adalbertojr-code/casamento-kenji-duda.git
cd casamento-kenji-duda
```

2. Sirva a pasta com um servidor local. Por exemplo, com Python:

```bash
python3 -m http.server 8000
```

3. Abra http://localhost:8000 no navegador.

Também é possível abrir o arquivo `index.html` diretamente no navegador, mas servir a pasta localmente reproduz melhor o ambiente publicado.

## Autor

Desenvolvido por [Adalberto Júnior](https://github.com/adalbertojr-code).
