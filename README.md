# ROASaurus profit variable for server-side Google Tag Manager

A server variable template that returns the gross profit of the purchase in the event data, from
[ROASaurus](https://roasaurus.com), so a tag can send profit instead of revenue as its conversion value.

## Use

1. Add the template from the Community Template Gallery to your server container (or import `template.tpl` under Templates › Variable templates › New › ⋮ › Import).
2. Make an API key with the `profit:read` scope under Settings › API in ROASaurus.
3. Add a variable of type **ROASaurus profit** with that key, and use it in a tag's value field.

The variable reads `transaction_id`, `value` and `items` from the event and sends them to
`POST https://app.roasaurus.com/api/v1/profit`. It returns the order's own contribution margin when ROASaurus has the
order, else the value minus each line's product cost, else the store's margin ratio × the value. When the call fails or
takes longer than the timeout, it returns the event's own value, or the fallback you set.
Documentation: https://roasaurus.com/help/integrations/google-tag-manager#profit
