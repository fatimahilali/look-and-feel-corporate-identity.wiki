


| **Element**                        | **Toegepaste Regel**                     | **Resultaatkleur** | **Waarom?**                                                                 |
|------------------------------------|------------------------------------------|--------------------|-----------------------------------------------------------------------------|
| `<h2>` zonder class                | `h2 { color: purple; }`                  | purple             | De elementselector wordt toegepast omdat er geen specifieke class of ID is. |
| `<h2 class="heading-medium">`      | `.heading-medium { color: pink; }`       | pink               | De classselector `.heading-medium` heeft een hogere specificity dan de elementselector. |
| `<h2 class="heading-medium green">` | `.green { color: green; }`               | green              | De class `.green` wordt toegepast omdat deze later in de CSS staat en dezelfde specificity heeft. |
| `<h2 class="heading-medium test" id="heading">` | `#heading { color: var(--highlight-color); }` | yellow | De ID-selector is krachtiger dan de classselector en overschrijft deze.     |
