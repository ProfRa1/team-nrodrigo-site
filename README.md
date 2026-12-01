# Team NRodrigo — site institucional

Site estático em HTML, CSS e JavaScript, pronto para publicar no GitHub Pages.

## Publicar

1. Envie os arquivos deste diretório para a raiz de um repositório GitHub.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, selecione `main` e a pasta `/ (root)`.
4. Salve e aguarde a URL de publicação aparecer nessa página.

O site usa o Instagram da equipe como contato para informações de localização, horários e aulas. Atualize o conteúdo se quiser adicionar esses dados.

## Área de vídeos

A seção **Vídeos** já está na página, com espaços preparados para aulas de clinch, sparring e fundamentos. Os cards mostram “Aula em breve” até receberem links ou arquivos reais.

Para publicar uma aula, substitua o bloco `.video-poster` do card correspondente por um player, por exemplo:

```html
<video controls preload="metadata" poster="videos/capa-clinch.jpg">
  <source src="videos/clinch-controle.mp4" type="video/mp4">
  Seu navegador não conseguiu reproduzir este vídeo.
</video>
```

Coloque os arquivos na pasta `videos/` ou use um player incorporado do YouTube/Vimeo. Prefira vídeos otimizados para web para manter a página leve.

## Publicação automática no GitHub Pages

O workflow em `.github/workflows/pages.yml` publica o site automaticamente quando os arquivos são enviados para `main` ou `master`.

Para colocar o site no ar, crie um repositório GitHub para este projeto, envie os arquivos e, em **Settings → Pages**, escolha **GitHub Actions** como fonte. O endereço público aparecerá na execução concluída do workflow.

