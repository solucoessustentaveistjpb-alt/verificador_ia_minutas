# Verificador IA em Textos Jurídicos e Acadêmicos

Ferramenta de apoio à revisão de minutas jurídicas e textos acadêmicos. O programa lê o texto no navegador, aponta citações, fatos, riscos de conteúdo gerado por IA, problemas de gramática e sinais de segurança, e gera relatórios para conferência humana. Os achados são indícios por regras de leitura; a validação jurídica permanece com o magistrado.

## Site publicado

[https://solucoessustentaveistjpb-alt.github.io/verificador_ia_minutas/](https://solucoessustentaveistjpb-alt.github.io/verificador_ia_minutas/)

## Principais funcionalidades

- Entrada da minuta por colagem ou arquivo `.docx`, `.pdf`, `.txt` ou `.md`.
- Fontes para comparação (autos, decisões, legislação), coladas ou abertas em arquivo.
- Contexto opcional: prompt original, finalidade do texto e parâmetros adicionais.
- Resumo da verificação, com situação geral e contagem dos achados.
- Itens e texto: trechos marcados, filtros e conferência de citações e fatos.
- Autoria por IA: estimativa por indícios, com contexto de uso, política de limiar e mapa de parágrafos. O percentual não é prova.
- Gramática do português culto do Brasil (grafia, acentuação, crase, concordância, regência, pontuação e coesão).
- Segurança e cobertura: comandos suspeitos, resíduos de IA, texto oculto, cobertura da leitura, comandos da minuta e lacunas.
- Laboratório de detecção: teste de robustez, calibração com corpus próprio e valor preditivo.
- Saídas: relatório diagnóstico, relatório de auditoria, versão higienizada, texto corrigido, prompt de auditoria e arquivo da verificação.
- Tema claro e escuro.

A aba **Ajuda e limites** descreve o que o programa verifica e o que fica de fora (por exemplo, existência real de precedente, OCR de imagens e certeza de autoria por IA).

## Como usar

1. Abra o site publicado.
2. Na aba **Minuta e fontes**, cole o texto ou abra o arquivo da minuta.
3. Inclua as fontes, se houver, com um nome, ID ou evento para cada uma.
4. Clique em **Verificar**.
5. Percorra as abas de resultado, confira os itens e, se precisar, gere um relatório na aba **Saídas e relatórios**.
6. Use **Exemplo** para ver uma verificação de demonstração e **Limpar** para recomeçar.

O processamento ocorre neste navegador. A página carrega fontes e bibliotecas da internet (Google Fonts, JSZip e PDF.js) para exibir o texto e ler `.docx` e `.pdf`.

## Dados, backup e exportação

A minuta, as fontes e o resultado da verificação ficam só na memória da página. Recarregar ou fechar o navegador descarta esse conteúdo.

O `localStorage` guarda a preferência de tema (`vc_tema`: claro ou escuro). O programa não usa `IndexedDB` e não importa uma verificação salva.

Para guardar o trabalho, use a aba **Saídas e relatórios**:

- **Salvar verificação**: arquivo `.docx`, `.txt` ou `.md` com as indicações de correção e o relatório.
- **Relatório diagnóstico**: geração na tela e salvamento em `.docx`, `.txt` ou `.md`.
- Demais saídas podem ser copiadas ou salvas pelo navegador a partir do texto gerado.

Esses arquivos ficam no computador de quem os salvou. O programa não os reabre como sessão de verificação.

## Estrutura de arquivos

| Arquivo | Função |
|---|---|
| `index.html` | Aplicativo completo (interface, estilos e lógica) |
| `README.md` | Esta documentação |
| `.nojekyll` | Publicação estática no GitHub Pages, sem Jekyll |
| `.github/workflows/static.yml` | Publica o conteúdo do repositório no GitHub Pages |

## Como atualizar

1. Altere os arquivos necessários em uma branch.
2. Abra um Pull Request para a `main`.
3. Depois da mesclagem na `main`, o workflow `Deploy static content to Pages` publica o site. O endereço permanece o mesmo.

Também é possível disparar o workflow manualmente na aba **Actions** do repositório.
