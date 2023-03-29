# Boas-vindas ao Paths-Viewer Wiki!

Ao lado, na sidebar, temos alguns dos tópicos elencados para essa Wiki, com informações sobre o Paths-Viewer.

## Sobre

Paths-Viewer, uma ferramenta de visualização de dados espaço-temporais , mostra a geolocalização de objetos no espaço em função do tempo, podendo ser em tempo real ou pós-evento. Essa ferramenta nos permite estudar padrões e analisar diferentes cenários, como traces de 5g georeferenciados.

## Instalação

Existem 3 formas de instalar a ferramenta:
- Development Environment: instalar nvm, git e yarn no próprio terminal.
- Docker: 
- Vercel: fazer uso do repositório e configurar as variáveis de ambiente.

## Arquitetura

Essa ferramenta foi desenvolvida usando plataformas e linguagens como yarn v3, typescript, nextjs, firebase, google maps javascript api e python.
O sistema (interface web e servidor/API) foi desenvolvido em NextJS. Ambos os modos de operação compartilham uma visualização dos objetos sobre um mapa de terreno ou satélite com base no Maps JavaScript API. A ingestão de dados no modo em tempo real é feita com o uso do Cloud Firestore, que faz parte da plataforma Firebase e com uso de um código em Python.
