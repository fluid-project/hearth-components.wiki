The Input component is used to create an input with validation status using `aria-invalid`. It must be used in combination with related [Label](Label), [Hint](Hint), and [Error](Error) components.

## Example Usage

The following example shows an input for a user's name which has validation error support with a named [message bag](https://laravel.com/docs/13.x/validation#named-error-bags).

```blade
<div class="field @error('fullname', 'updateProfileInformation') field--error @enderror">
  <x-hearth-label for="fullname" :value="__('Full Name')" />
  <x-hearth-input name="fullname" required :value="old('fullname', $user->fullname ?? '')" bag="updateProfileInformation" />
  <x-hearth-error for="fullname" bag="updateProfileInformation" />
</div>
```

The following example shows an input for a user's title which is linked to a [Hint](Hint) using [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby).

```blade
<div class="field @error('title', 'updateProfileInformation') field--error @enderror">
  <x-hearth-label for="title" :value="__('Title')" />
  <x-hearth-input name="title" required hinted :value="old('title', $user->title ?? '')" bag="updateProfileInformation" />
  <x-hearth-hint for="title">{{ __('Your job title, e.g. Product Designer, Senior Developer.') }}</x-hearth-hint>
</div>
```
