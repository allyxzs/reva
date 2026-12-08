# REVA — Validador e Testador de Regex Visual

![Demonstração do REVA](assets/demo.gif)

**REVA** é uma interface para testar expressões regulares **vendo** o que acontece: cada grupo de captura ganha a sua cor no texto, todos os matches são listados com os valores de cada grupo, e cada trecho da regex é explicado automaticamente em português.

> Regex não precisa ser um mistério. No REVA você escreve, vê o resultado destacado e lê o que cada parte faz — tudo ao vivo, sem instalar nada.

## Como usar

1. Abra o [`index.html`](index.html) direto no navegador — ou acesse a versão publicada no GitHub Pages.
2. Digite (ou cole) a sua regex no campo `/ ... /` e escolha as flags.
3. Cole o texto para testar.
4. Pronto: o resultado aparece destacado, com os matches, os grupos e a explicação — tudo atualizado a cada tecla.

![Interface completa do REVA](assets/print-app.png)

## O que o REVA faz

### Destaque colorido por grupo de captura

Cada grupo `(...)` recebe uma cor própria, aplicada diretamente no texto testado. O trecho que faz parte do match mas não está em nenhum grupo fica com destaque azul. Grupos aninhados mostram a cor do grupo mais interno.

![Texto com os grupos de captura destacados por cor](assets/print-destaque.png)

### Lista de matches e grupos

Cada match mostra a posição onde começa, o texto casado e um chip colorido para cada grupo (`$1`, `$2`, …) com o valor capturado — ou "não casou", quando o grupo é opcional e ficou vazio.

### Explicação automática, trecho por trecho

Um explicador embutido lê a sua regex e descreve cada token em português claro:

| Trecho | O que o REVA explica |
| --- | --- |
| `([\w.]+)` | Grupo de captura 1: um caractere que seja letra, dígito, sublinhado ou ponto — repetido uma ou mais vezes |
| `\d{3}` | Um dígito, repetido exatamente 3 vezes |
| `(?=.*[A-Z])` | Lookahead positivo: o que vem depois precisa ter uma letra maiúscula, mas não é consumido |
| `(?:...)` | Grupo sem captura (só agrupa, não aparece nos resultados) |
| `[a-z]` | Um caractere que seja de 'a' a 'z' |
| `*?` | Zero ou mais vezes, preguiçoso (pega o menor possível) |

O explicador entende literais, classes `[...]`, quantificadores (`* + ? {n} {n,m}` e as versões preguiçosas), grupos de captura, nomeados `(?<nome>...)`, não-capturantes `(?:...)`, lookahead/lookbehind, âncoras, alternância `|`, escapes (`\d \w \s \b \n`…) e retro-referências (`\1`).

### Flags

| Flag | Efeito |
| --- | --- |
| `g` | Global — encontra todos os matches |
| `i` | Ignora maiúsculas/minúsculas |
| `m` | Multilinha — `^` e `$` valem por linha |
| `s` | DotAll — o ponto casa também com quebra de linha |
| `u` | Unicode |
| `y` | Sticky — casa a partir do `lastIndex` |

### Presets prontos

Um clique carrega regex + texto de exemplo:

| Preset | Regex |
| --- | --- |
| E-mail | `([\w.]+)@([\w-]+)\.([a-z]{2,})` |
| Telefone BR | `\(?([0-9]{2})\)?\s?(9?[0-9]{4})-?([0-9]{4})` |
| CPF | `([0-9]{3})\.([0-9]{3})\.([0-9]{3})-([0-9]{2})` |
| URL | `(https?)://([\w.-]+)(/[^\s]*)?` |
| Data dd/mm/aaaa | `([0-9]{2})/([0-9]{2})/([0-9]{4})` |
| CEP | `([0-9]{5})-?([0-9]{3})` |
| Senha forte | `^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$` |
| Cor hexadecimal | `(#[0-9a-fA-F]{6})` |

### Link compartilhável e salvamento automático

O endereço da página sempre acompanha o seu trabalho: a regex, as flags, o texto de teste e a substituição ficam guardados na URL (em `#p=...&f=...&t=...&r=...`). O botão **🔗 Copiar link desta regex** copia esse endereço — é só mandar para alguém que a pessoa abre o REVA com tudo pronto, sem precisar digitar nada.

E se fechar a aba sem copiar o link, não tem problema: o último estado também é salvo automaticamente no navegador e restaurado quando você voltar. Colar um link de outra regex numa aba já aberta do REVA também funciona — a página troca para o conteúdo do link na hora.

### Substituição

O campo de substituição mostra a prévia do resultado ao vivo, com suporte a `$1`, `$2`, `$&` (match inteiro), `` $` `` (texto antes) e `$'` (texto depois).

### Erros amigáveis

Regex inválida não quebra nada: o REVA mostra a mensagem de erro do navegador e uma dica do que conferir (parênteses, colchetes e chaves sem fechar, barra invertida no fim do padrão).

## Como funciona por dentro

- **Arquivo único, zero dependências:** todo o app vive em `index.html` (HTML + CSS + JavaScript puro). Funciona abrindo o arquivo ou no GitHub Pages.
- **Destaque preciso:** usa a flag `d` (`hasIndices`) do `RegExp` para saber exatamente onde cada grupo começa e termina no texto, sem aproximações.
- **Explicador próprio:** um tokenizador percorre o padrão e gera a descrição de cada trecho, com a numeração dos grupos na ordem em que os parênteses abrem. Chaves soltas (`{`, `}`) são tratadas como literais, então regexes como `a{b}` explicam sem travar.
- **Link compartilhável:** o estado (regex, flags, texto e substituição) vive na URL e também é salvo no `localStorage` — abrir um link restaura tudo, e trocar o link numa aba aberta restaura na hora.
- **Tempo de execução:** cada teste mede e exibe quantos milissegundos a regex levou no texto.

## Guia rápido embutido

O app traz uma tabela de referência dos tokens mais usados (`\d`, `\w`, `[a-z]`, `*`, `+`, `{n,m}`, `(...)`, `(?:...)`, `|`, `\b`…), direto na página.

## Licença

MIT — use, modifique e compartilhe à vontade.
