## Cards

### Create

MS Docs: [AdaptiveCard](https://adaptivecards.io/explorer/AdaptiveCard.html)

```lua
    DeferralCards.Card:Create({
        body = {
            DeferralCards.CardElement:Image({
                url = '',
                size = 'small',
                horizontalAlignment = 'center'
            }),
            DeferralCards.CardElement:TextBlock({
                text = 'Text',
                weight = 'Light',
                horizontalAlignment = 'center'
            }),
        }
    })
```

## Elements

### TextBlock

MS Docs: [TextBlock](https://adaptivecards.io/explorer/TextBlock.html)

```lua
   DeferralCards.CardElement:TextBlock({
        size = 'small',
        weight = 'Light',
        text = 'Some text',
        wrap = true
    })
```

### Image

MS Docs: [Image](https://adaptivecards.io/explorer/Image.html)

```lua
   DeferralCards.CardElement:Image({
        url = 'https://via.placeholder.com/100x100?text=Temp+Image'
    })
```

### Media

MS Docs: [Media](https://adaptivecards.io/explorer/Media.html)

```lua
   DeferralCards.CardElement:Media({
        poster = 'https://adaptivecards.io/content/poster-video.png',
        sources = {}
    })
```

### Media Source

MS Docs: [MediaSource](https://adaptivecards.io/explorer/MediaSource.html)

```lua
   DeferralCards.CardElement:MediaSource({
        mimeType = 'video/mp4',
        url = ''
    })
```

### Rich Text Block Item

MS Docs: [MediaSource](https://adaptivecards.io/explorer/RichTextBlockItem.html)

```lua
       DeferralCards.CardElement:RichTextBlockItem({
        text = 'Item 1',
        size = 'small',
        color = 'good',
        isSubtle = true,
        weight = 'small',
        highlight = true,
        italic = false,
        strikethrough = false,
        fontType = 'monospace'
    })
```

### Rich Text Block

MS Docs: [RichTextBlock](https://adaptivecards.io/explorer/RichTextBlock.html)

```lua
   DeferralCards.CardElement:RichTextBlock({
        horizontalAlignment = 'center',
        inline = {
            DeferralCards.CardElement:RichTextBlockItem({
                text = 'Item 1',
                size = 'small',
                color = 'good',
                isSubtle = true,
                weight = 'small',
                highlight = true
            }),
            DeferralCards.CardElement:RichTextBlockItem({
                text = 'Item 2',
                size = 'medium',
                color = 'good',
                isSubtle = false,
                weight = 'large',
                highlight = false
            })
        }
    })
```

### Text Run

MS Docs: [TextRun](https://adaptivecards.io/explorer/TextRun.html)

```lua
   DeferralCards.CardElement:TextRun({
        text = 'Text',
        color = 'good',
        fontType = 'monospace',
        highlight = false,
        isSubtle = false,
        italic = false,
        size = 'small',
        strikethrough = false,
        underline = false,
        weight = 'medium'
    })
```

## Containers

### Create

MS Docs: [Container](https://adaptivecards.io/explorer/Container.html)

```lua
   DeferralCards.Container:Create({
        items = {}
    })
```

### ActionSet

MS Docs: [ActionSet](https://adaptivecards.io/explorer/ActionSet.html)

```lua
   DeferralCards.Container:ActionSet({
        actions = {},
    })
```

### ColumnSet

MS Docs: [ColumnSet](https://adaptivecards.io/explorer/ColumnSet.html)

```lua
   DeferralCards.Container:ColumnSet({
        columns = {}
    })
```

### Column

MS Docs: [Column](https://adaptivecards.io/explorer/Column.html)

```lua
   DeferralCards.Container:Column({
        items = {},
        width = 'auto'
    })
```

### Fact

MS Docs: [Fact](https://adaptivecards.io/explorer/Fact.html)

```lua
   DeferralCards.Container:Fact({
        title = 'Title',
        value = 'Value'
    })
```

### FactSet

MS Docs: [FactSet](https://adaptivecards.io/explorer/FactSet.html)

```lua
   DeferralCards.Container:FactSet({
        facts = {
            DeferralCards.Container:Fact({
                title = 'Title 1',
                value = 'Value 1'
            }),
            DeferralCards.Container:Fact({
                title = 'Title 2',
                value = 'Value 2'
            })
        }
    })
```

### ImageSetItem

MS Docs: [ImageSetItem](https://adaptivecards.io/explorer/ImageSetItem.html)

```lua
   DeferralCards.Container:ImageSetItem({
        type = 'Image',
        url = 'https://adaptivecards.io/content/cats/1.png'
    })
```

### ImageSet

MS Docs: [ImageSet](https://adaptivecards.io/explorer/ImageSet.html)

```lua
   DeferralCards.Container:ImageSet({
        images = {
            DeferralCards.Container:ImageSetItem({
                type = 'Image',
                url = 'https://adaptivecards.io/content/cats/1.png'
            }),
            DeferralCards.Container:ImageSetItem({
                type = 'Image',
                url = 'https://adaptivecards.io/content/cats/2.png'
            })
        }
    })
```

## Actions

### OpenUrl

MS Docs: [OpenUrl](https://adaptivecards.io/explorer/Action.OpenUrl.html)

```lua
   DeferralCards.Action:OpenUrl({
        title = 'Title',
        url = 'https://www.google.co.uk/'
    })
```

### Submit

MS Docs: [Submit](https://adaptivecards.io/explorer/Action.Submit.html)

```lua
   DeferralCards.Action:Submit({
        title = 'Title',
        id = 'id'
        data = {
            x = 10
        }
    })
```

### ShowCard

MS Docs: [ShowCard](https://adaptivecards.io/explorer/Action.ShowCard.html)

```lua
   DeferralCards.Action:ShowCard({
        title = 'Title',
        card = {}
    })
```

### TargetElement

MS Docs: [TargetElement](https://adaptivecards.io/explorer/TargetElement.html)

```lua
   DeferralCards.Action:TargetElement({
        elementId = 'element_1',
        isVisible = true
    })
```

### ToggleVisibility

MS Docs: [ToggleVisibility](https://adaptivecards.io/explorer/Action.ToggleVisibility.html)

```lua
   DeferralCards.Action:ToggleVisibility({
        title = 'Title',
        targetElements = {
            Deferralcards.Action:TargetElement({
                elementId = 'element_1',
                isVisible = true
            }),
            Deferralcards.Action:TargetElement({
                elementId = 'element_2',
                isVisible = true
            })
        }
    })
```

### Execute

MS Docs: [Execute](https://adaptivecards.io/explorer/Action.Execute.html)

```lua
   DeferralCards.Action:Execute({
        title = 'Title',
        verb = 'Verb',
        data = {
            x = 10
        }
    })
```

## Inputs

### Text

MS Docs: [Text](https://adaptivecards.io/explorer/Input.Text.html)

```lua
   DeferralCards.Input:Text({
        id = 'input_text',
        text = 'Text',
        title = 'Title',
        placeholder = 'Placeholder'
    })
```

### Number

MS Docs: [Number](https://adaptivecards.io/explorer/Input.Number.html)

```lua
   DeferralCards.Input:Number({
        id = 'input_number',
        placeholder = 'Placeholder',
        min = 1,
        max = 10,
        value = 5
    })
```

### Date

MS Docs: [Date](https://adaptivecards.io/explorer/Input.Date.html)

```lua
   DeferralCards.Input:Date({
        id = 'input_date',
        placeholder = 'Placeholder',
        value = '2021-08-13'
    })
```

### Time

MS Docs: [Time](https://adaptivecards.io/explorer/Input.Time.html)

```lua
   DeferralCards.Input:Time({
        id = 'input_time',
        placeholder = 'Placeholder',
        min = '00:00',
        max = '23:59',
        value = '19:00'
    })
```

### Toggle

MS Docs: [Toggle](https://adaptivecards.io/explorer/Input.Toggle.html)

```lua
   DeferralCards.Input:Toggle({
        id = 'input_toggle',
        title = 'Title',
        value = 'true',
        valueOn = 'true',
        valueOff = 'false'
    })
```

### Choice

MS Docs: [Choice](https://adaptivecards.io/explorer/Input.Choice.html)

```lua
   DeferralCards.Input:Choice({
        title = 'Title',
        value = 'Value'
    })
```

### ChoiceSet

MS Docs: [ChoiceSet](https://adaptivecards.io/explorer/Input.ChoiceSet.html)

```lua
   DeferralCards.Input:ChoiceSet({
        placeholder = 'Text',
        choices = {
            DeferralCards.Input:Choice({
                title = 'Title 1',
                value = 'Value 1'
            }),
            DeferralCards.Input:Choice({
                title = 'Title 2',
                value = 'Value 2'
            })
        }
    })
```