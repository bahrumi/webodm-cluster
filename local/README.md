# WebODM em um único Mac

Esta pasta pode ser colocada como `local/` na raiz de `webodm-cluster`. O WebODM, o banco, a fila e o NodeODX rodam no Docker Desktop deste Mac. O NodeODX é o único nó de processamento e fica acessível ao WebODM pela rede interna do Docker. A interface é publicada apenas no próprio Mac. O modo local usa volumes próprios para projetos e resultados.

## Ligar e processar

1. Abra o Docker Desktop e espere o Docker iniciar.
2. No Terminal, entre nesta pasta e execute `bash ./webodm-local start`. A primeira inicialização baixa as imagens dos contêineres.
3. Abra <http://localhost:8000> e crie a conta de administrador na primeira visita. No menu de nós de processamento, confira se o nó local aparece online. Caso precise adicioná-lo, use `node-odx-1` como endereço e `3000` como porta.
4. Crie um projeto, selecione as fotos originais sobrepostas de um mesmo voo e inicie a tarefa com as opções padrão. Para a primeira demonstração, use um conjunto pequeno. Há exemplos públicos no [repositório ODMdata](https://github.com/OpenDroneMap/ODMdata).
5. Acompanhe o progresso e abra a aba de mapa quando a tarefa terminar. Mostre o ortomosaico e onde baixar os resultados.
6. Para parar, execute `bash ./webodm-local stop`. Os volumes mantêm os projetos para a próxima execução.

Use `bash ./webodm-local status` e `bash ./webodm-local logs` para diagnosticar a inicialização. Se a porta 8000 estiver ocupada, use `WO_PORT=8001 bash ./webodm-local start` e abra <http://localhost:8001>.

## Roteiro para o vídeo

- **Abertura.** “Vou iniciar o WebODM neste Mac e processar fotos de drone com o nó local.”
- **Inicialização.** Mostre o Docker Desktop em execução, rode `bash ./webodm-local start` e abra o WebODM. Grave após criar a conta ou pause durante a digitação da senha.
- **Processamento.** Mostre o nó local online, crie um projeto, selecione as fotos e inicie a tarefa. Abra o andamento para mostrar que o processamento começou.
- **Resultado.** Retome a gravação quando a tarefa terminar. Mostre o ortomosaico no mapa e o menu para baixar os arquivos.
- **Encerramento.** Mostre `bash ./webodm-local stop` e explique que os projetos ficam salvos.

Para gravar no macOS, use `Shift + Command + 5`, selecione a área da tela e, em Opções, escolha o microfone se quiser narrar. Você pode fazer a gravação em duas partes para pular a espera do processamento.
