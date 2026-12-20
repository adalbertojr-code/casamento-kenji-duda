# Kenji & Duda — Plataforma Digital de Casamento

Site de casamento desenvolvido com HTML, CSS e JavaScript puro.

## Demo

Acesse a versão publicada: [https://kenjieduda.com.br](https://kenjieduda.com.br)

## Funcionalidades

- Contagem regressiva para o casamento
- Programação do evento e informações dos locais, com mapa
- Confirmação de presença (RSVP) com Firebase Auth e Realtime Database
- Lista de presentes com reserva e pagamento via Pix, com Firebase Auth e Realtime Database
- Galeria de fotos
- Perguntas frequentes

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Firebase Auth
- Firebase Realtime Database, usado no RSVP e na lista de presentes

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

3. Abra [http://localhost:8000](http://localhost:8000) no navegador.

Também é possível abrir o arquivo `index.html` diretamente no navegador, mas servir a pasta localmente é o recomendado para testar todos os recursos. Os recursos de RSVP e lista de presentes dependem da configuração do Firebase associada ao site.

---

Projeto desenvolvido por Adalberto Júnior.
GitHub: https://github.com/adalbertojr-code
