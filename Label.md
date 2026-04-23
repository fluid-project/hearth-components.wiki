The Label component is used to create a label for an input.

## Example Usage

The following example shows a label component used alongside a [Textarea](Textarea). The label is linked by referencing the `name` property of the textarea (if the related input has a `name` property and an `id` property, the `id` property must be referenced instead).

```blade
<x-hearth-label for="bio" :value="__('Biography')" />
<x-hearth-textarea name="bio" :value="old('bio', '')" />
```
