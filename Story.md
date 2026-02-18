Information of a story where the dataset is included.

Following parameters are configurable:

Element | Type | Description
-- | -- | --
**Id** | string | Optional. Unique identifier of the story. Matches the filename without the .md suffix. Rendered URL and raw URL are automatically inferred from ``stories_endpoint.raw_url`` and ``stories_endpoint.rendered_url`` configured for the catalog respectively.
**Url** | string | Optional. Absolute URL to the rendered story. (https://dashboard_url/story?id=id). Raw MD File URL is automatically inferred from the story ID and uses ``stories_endpoint.raw_url`` configured for the catalog).
**Name** | string | Optional. The title of the Story. If not provided, filename is used as a fallback.

Either ``Url`` or ``Id`` need to be configured.

Example configuration:

```
Stories:
    - Name: Story on Urban Indicators: Biodiversity, Heat Islands and more
      Url: https://race.esa.int/story/?id=IDEAS
    - Name: Story on tracking the Po river from space
      Id: water_turbidity_CNR_story
```

