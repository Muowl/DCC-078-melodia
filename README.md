# DCC078 - Padrões de Projeto: Trabalho Final

**Aluno:** Felipe Lazzarini Cunha

## Tema

Melodia é um serviço simplificado de streaming de músicas e podcasts. O sistema mantém um catálogo, monta playlists e importa faixas de um serviço externo. A reprodução e o serviço externo são simulados.

## Estrutura do Projeto

- `Midia`, `Musica` e `Podcast`: conteúdos disponíveis no serviço.
- `MidiaFactory`: cria os conteúdos a partir do tipo informado.
- `Catalogo`: catálogo compartilhado por todo o sistema.
- `Playlist` e `PlaylistBuilder`: playlist e sua montagem.
- `FaixaExterna`, `FaixaImportavel` e `FaixaExternaAdapter`: importação de faixas de outro serviço.

## Testes

Com JDK 11 ou superior e Maven:

```bash
mvn test
```
