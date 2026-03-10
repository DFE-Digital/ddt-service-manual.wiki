GitHub issue: [#55](https://github.com/DFE-Digital/ddt-service-manual/issues/55)

## Initial purpose

To enable short form content on a single topic or theme. This wouldn't contain multiple pages, like a detailed guide. 

## Decision

We are not progressing with this, as we can utilise the existing detailed guide content model and treat this as a single page if the detailed guide has no child pages. This enabled us to work with content more easily, prevent issues with slugs being shared for common pages like "overview" across content types. 

This also has the benefit of being able to treat all content types for guidance equally and be able to reorder priority within collections. Separate content models wouldn't allow us to do this, for example we couldn't have this list of conten:

- detailed guide
- single page guide
- detailed guide
- single page guide

as content would need to be grouped by type, effectively prioritising one over the other. 

- detailed guide
- detailed guide
- single page guide
- single page guide

Using the single content model allows us to have content in any order or priority within a collection section. 