Tsurukame supports Universal Links and has its own Custom URL Scheme. Other apps [can use these](https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content#Support-universal-links) to open Tsurukame, either at the home screen, the reviews or lessons screen, or at a particular subject.

All paths below are supported on both `https://tsurukame.app/<path>` and `tsurukame:<path>`:

| Path                     | Description                                     | Universal link example                  | Custom URL scheme example   |
| ------------------------ | ----------------------------------------------- | --------------------------------------- | --------------------------- |
| `/`                      | Open Tsurukame                                  | https://tsurukame.app                   | tsurukame:                  |
| `/reviews`               | Open the reviews screen                         | https://tsurukame.app/reviews           | tsurukame:reviews           |
| `/wrap-up`               | Wrap up the current review session              | https://tsurukame.app/wrap-up           | tsurukame:wrap-up           |
| `/lessons`               | Open the lessons screen                         | https://tsurukame.app/lessons           | tsurukame:lessons           |
| `/subject/<id>`          | Open the details for the item by its Subject ID | https://tsurukame.app/subject/42        | tsurukame:subject/42        |
| `/radical/<japanese>`    | Open the details for the radical                | https://tsurukame.app/radical/人        | tsurukame:radical/人        |
| `/kanji/<japanese>`      | Open the details for the kanji                  | https://tsurukame.app/kanji/出          | tsurukame:kanji/出          |
| `/vocabulary/<japanese>` | Open the details for the vocabulary             | https://tsurukame.app/vocabulary/ビー玉  | tsurukame:vocabulary/ビー玉 |