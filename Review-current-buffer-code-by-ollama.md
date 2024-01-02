## Description

Review current buffer code by ollama (codellama).

Prompt is customable.

## Needs

- [Omochice/tataku-collector-buffer](https://github.com/Omochice/tataku-collector-buffer)
- [Omochice/tataku-processor-eta](https://github.com/Omochice/tataku-processor-eta)
- [Omochice/tataku-processor-ollama](https://github.com/Omochice/tataku-processor-ollama)
- [Omochice/tataku-emitter-window](https://github.com/Omochice/tataku-emitter-window)

## Recipe

```vim
let g:tataku_recipes = #{
      \ 'review': #{
      \   collector: #{ name: 'buffer' },
      \   processor: [
      \     #{
      \       name: 'eta',
      \       options: #{
      \         type: 'file',
      \         tempalteDirectory: 'Path/to/template/dir',
      \         templateFileName: 'templatefile.eta',
      \       },
      \     },
      \     #{
      \       name: 'ollama',
      \       options: #{
      \         model: 'codellama',
      \       },
      \     },
      \   }],
      \   emitter: #{
      \     name: 'window',
      \     options: #{
      \       cmd: 'tabedit',
      \       bufname: 'ollama///review',
      \       filetype: 'markdown',
      \     }
      \   }
      \ }
```

`Path/to/template/dir/templatefile.eta`

````eta
Please review below code:

If you find something that could be improved, please point out how I can fix it.

```<%= it.filetype %>

<%= it.content %>

```
````