## Description

Translate current line text to japanese.

## Needs

- [Omochice/tataku-collector-current_line](https://github.com/Omochice/tataku-collector-current_line)
- [Omochice/tataku-processor-intl_segmenter](https://github.com/Omochice/tataku-processor-intl_segmenter)
- [Omochice/tataku-processor-google_translate](https://github.com/Omochice/tataku-processor-google_translate)
- [Omochice/tataku-processor-split_by_displaywidth](https://github.com/Omochice/tataku-processor-split_by_displaywidth)
- [Omochice/tataku-emitter-nvim_floatwin](https://github.com/Omochice/tataku-emitter-nvim_floatwin)

## Recipe

```vim
let g:tataku_recipes = #{
      \   translate_en_to_ja: #{
      \     collector: #{
      \       name: 'current_line',
      \     },
      \     processor: [
      \       #{
      \         name: 'intl_segmenter',
      \         options: #{ locale : 'en' }
      \       },
      \       #{
      \         name: 'google_translate',
      \         options: #{
      \           source: 'en',
      \           target: 'ja',
      \         }
      \       },
      \       #{
      \         name: 'intl_segmenter',
      \         options: #{ locale : 'ja' }
      \       },
      \       #{
      \         name: 'split_by_displaywidth',
      \         options: #{
      \           width: &columns - 2,
      \           float: 'left',
      \           is_wrap : v:true,
      \         }
      \       },
      \     ],
      \     emitter: #{
      \       name: 'nvim_floatwin',
      \       options: #{ border : 'single' }
      \     }
      \   },
      \ }
```