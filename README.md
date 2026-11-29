Acesse aqui: https://projetos-professor-esmael.github.io/mathema-formacao-docente/

# Mathema — Formação Continuada em Matemática

Aplicação web estática, responsiva e compatível com GitHub Pages. Desenvolvida com HTML, CSS e JavaScript puro, sem etapa de build.

## Publicação no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie os arquivos desta pasta para a raiz do repositório.
3. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Salve e aguarde a publicação.

## Funcionalidades incluídas
- Dashboard com indicadores derivados das atividades registradas.
- Trilha com 10 módulos temáticos e conclusão manual.
- Banco inicial de 15 questões autorais, alternativas e resolução comentada.
- Mapeamento local de palavras-chave de edital para módulos da trilha.
- Área de análise de resolução manuscrita com rubrica de autoavaliação.
- Gerador de listas e simulados usando impressão do navegador (Salvar como PDF).
- Catálogo com 161 documentos do acervo ZIP original e importação de materiais (registro local).
- Exportação e importação de backup JSON.
- Tema claro/escuro, layout responsivo e dados salvos em localStorage.

## Sobre o acervo inicial
O ZIP recebido contém 161 documentos e aproximadamente 283 MB. Ele não foi incluído nesta pasta porque o GitHub bloqueia arquivos individuais acima de 100 MB e um repositório com esse volume não é adequado para publicação no GitHub Pages. O arquivo `acervo-manifest.json` contém o índice dos documentos. Mantenha o ZIP original em armazenamento próprio e, se necessário, disponibilize-o em serviço de arquivos com controle de acesso. A aplicação permite registrar materiais adicionados pelo usuário.

## Limitações técnicas desta versão
- O mapeamento do edital é local e baseado em palavras-chave; não é uma interpretação semântica completa nem substitui a leitura do edital.
- A imagem manuscrita pode ser selecionada/visualizada, mas não há OCR, reconhecimento de escrita matemática ou correção automática por IA. O relatório atual é uma rubrica de autoavaliação guiada. Uma correção automatizada confiável exige serviço de backend/API com visão computacional, autenticação, política de privacidade e controle de custos; não se deve colocar chaves secretas no JavaScript público do GitHub Pages.
- O cadastro de materiais registra metadados no navegador; não envia arquivos para um servidor nem extrai automaticamente o conteúdo dos documentos.
- O progresso é local ao navegador/dispositivo. Exporte backups JSON regularmente para não perder os dados ao limpar o armazenamento.
- A geração de PDF usa a função de impressão do navegador.

## Direitos autorais
Os materiais do acervo pertencem aos respectivos titulares. O catálogo não concede licença de redistribuição. Defina a licença do código próprio no repositório e mantenha separados os conteúdos de terceiros.

Idealização: **Professor Esmael** — Professor de Informática, Especialista em Algoritmos e Lógica de Programação. Instagram: [@esmaelssz](https://www.instagram.com/esmaelssz/) · [GitHub](https://github.com/Projetos-Professor-Esmael).
