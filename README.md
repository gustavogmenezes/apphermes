# App Hermes — páginas públicas

Site estático independente da Nautilus Tech & Logistics para publicação em
um repositório público. Não depende do monorepo, de Flutter, de Node, de
JavaScript, de credenciais ou de uma API. Não crie nem copie arquivos de
configuração internos do aplicativo para este repositório público.

## Conteúdo

| Arquivo | Finalidade |
| --- | --- |
| `index.html` | Política de Privacidade |
| `account-deletion.html` | Pedido de exclusão de conta e dados associados |
| `data-deletion.html` | Pedido de exclusão de dados sem necessariamente encerrar a conta |
| `assets/styles.css` | Estilo compartilhado, responsivo e sem dependências externas |
| `.nojekyll` | Publicação dos arquivos estáticos sem processamento Jekyll |

Todos os caminhos internos são relativos, inclusive o CSS. O site funciona
na raiz de um domínio ou no subdiretório de um projeto GitHub Pages.

## Publicar no GitHub Pages

1. Crie o repositório público `apphermes-public`.
2. Copie **o conteúdo desta pasta**, incluindo `.nojekyll` e `assets/`,
   para a raiz do novo repositório. Não copie o restante do monorepo.
3. Envie os arquivos para a branch `main`.
4. Em **Settings → Pages**, selecione **Deploy from a branch**, branch
   `main` e pasta **/(root)**.
5. Aguarde a publicação e ative **Enforce HTTPS**, se disponível.
6. Abra as três URLs em janela anônima e em um celular. Nenhuma deve exigir
   autenticação, acesso ao repositório ou instalação do aplicativo.

Para um repositório de projeto, use a base
`https://<proprietario>.github.io/apphermes-public/`:

| Campo nas lojas | URL |
| --- | --- |
| Política de Privacidade | `<base>` |
| Exclusão de conta | `<base>account-deletion.html` |
| Exclusão de dados | `<base>data-deletion.html` |

Use as URLs HTTPS **publicadas**, não links do GitHub para código-fonte,
`raw.githubusercontent.com`, endereços de preview ou estes exemplos com
`<base>`. Atualize os campos correspondentes no Google Play Console e a
política de privacidade no App Store Connect. Faça a declaração Data safety
corresponder ao tratamento real do aplicativo e de seus SDKs.

## Atendimento: compromisso operacional obrigatório

- Responsável: **Nautilus Tech & Logistics**; aplicativo: **App Hermes**.
- Canal público: **nautilus@nautilustl.com**, que deve ser monitorado.
- O botão `mailto:` abre o editor de e-mail; o usuário ainda precisa enviar.
  O endereço também é visível para cópia, sem depender de um cliente configurado.
- Após verificação proporcional de identidade, excluir ou anonimizar
  irreversivelmente os dados pessoais solicitados em **até 10 dias úteis**,
  incluindo cópias sob controle da equipe e medidas junto aos prestadores.
- Preservar registros empresariais para auditoria somente sem identificação
  pessoal, salvo obrigação legal específica. Remover apenas o nome não basta
  quando UID, imagem, localização ou histórico ainda identificam a pessoa.
- Se houver retenção legal de dados identificáveis, comunicar categorias,
  fundamento, finalidade e prazo. Não aplicar uma retenção ilimitada genérica.
- Confirmar o atendimento por e-mail e registrar somente a evidência mínima
  necessária ao controle do próprio pedido.

**O site não executa exclusões.** A existência de links válidos não substitui
o atendimento efetivo, não regulariza sozinha um fluxo de mera desativação e
não garante aprovação nas lojas. As promessas incluem dados em prestadores
e cópias; confirme que a operação consegue cumpri-las antes de publicar.
O texto foi preparado com as informações aprovadas pelo responsável e deve
ser revisado quando práticas, fornecedores ou obrigações mudarem.

## Verificação antes de reenviar às lojas

- As três páginas respondem HTTP 200 publicamente, com HTTPS e sem login.
- Nome do app e responsável correspondem às fichas das lojas.
- Links de navegação e CSS funcionam também no subdiretório do GitHub Pages.
- O e-mail recebe mensagens; testar com uma mensagem de teste, não dados reais.
- Pedidos funcionam sem reinstalar o app e sem enviar senha ou documentos
  desnecessários.
- A equipe consegue executar o prazo e a anonimização descritos.
- O fluxo dentro do app e a política nele exibida estão alinhados às páginas.
- Nenhum segredo, dado de cliente ou arquivo interno está no repositório público.

## Contratos de aceitação

- `FR-STOREWEB-001` / `TC-STOREWEB-001`: três documentos HTML públicos e
  identificados, com navegação relativa e CSS local.
- `FR-STOREWEB-002` / `TC-STOREWEB-002`: conta e dados têm pedidos por e-mail
  distintos, endereço visível, instruções, prazo e retenção; sem login, senha
  ou falso formulário de envio.
- `NFR-STOREWEB-001` / `TC-STOREWEB-003`: leitura em 320 px e desktop sem
  transbordamento horizontal, navegação por teclado, idioma e títulos definidos.
- A comprovação de publicação pública e recebimento do e-mail é feita
  **depois** da publicação; testes locais não comprovam esses dois pontos.

## Referências

- [Requisitos de exclusão de conta do Google Play](https://support.google.com/googleplay/android-developer/answer/13327111?hl=pt-BR)
- [Política de dados do usuário do Google Play](https://support.google.com/googleplay/android-developer/answer/10144311?hl=pt-BR)
- [Configuração de publicação do GitHub Pages](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
