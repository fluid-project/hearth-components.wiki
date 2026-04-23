The Textarea component is used to create a textarea with validation status using `aria-invalid`. It must be used in combination with related [Label](Label), [Hint](Hint), and [Error](Error) components.

## Example Usage

The following example shows a textarea for a user's biography which has validation error support with a named [message bag](https://laravel.com/docs/13.x/validation#named-error-bags).

```blade
<div class="field @error('bio', 'updateProfileInformation') field--error @enderror">
  <x-hearth-label for="bio" :value="__('Biography')" />
  <x-hearth-textarea name="bio" :value="old('bio', $user->bio ?? false)" required />
  <x-hearth-error for="bio" bag="updateProfileInformation" />
</div>
```

The following example shows an input for a user's biography which is linked to a [Hint](Hint) using [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby).

```blade
<div class="field">
    <x-hearth-label for="bio" :value="__('Biography')" />
    <x-hearth-textarea name="bio" :value="old('bio', $user->bio ?? false)" hinted />
    <x-hearth-hint for="bio">{{ __('Please enter a short biography for yourself which will be displayed on your profile page.') }}</x-hearth-hint>
</div>
```
