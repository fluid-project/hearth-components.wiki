The Hint component is used to create a hint for an input which is semantically linked to the input using [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) attribute.

## Example Usage

The following example shows a hint component used alongside a [Label](Label) and [Textarea](Textarea). The hint is linked via `aria-describedby` by referencing the `name` property of the textarea (if the related input has a `name` property and an `id` property, the `id` property must be referenced instead). The related input must also have the `hinted` attribute.

```blade
<x-hearth-label for="bio" :value="__('Biography')" />
<x-hearth-textarea name="bio" :value="old('bio', $user->bio ?? false)" hinted />
<x-hearth-hint for="bio">{{ __('Please enter a short biography for yourself which will be displayed on your profile page.') }}</x-hearth-hint>
```
