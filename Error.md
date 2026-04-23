The Error component is used to display a validation error for a given [Input](Input), [Textarea](Textarea), [Checkboxes](Checkboxes) or [Radio Buttons](Radio-Buttons) component.

## Example Usage

The following example shows an input for a user's name which has validation error support with a named [message bag](https://laravel.com/docs/13.x/validation#named-error-bags). If the form is submitted without the required `fullname` input, the resulting error message will be displayed via the error component.

```blade
<div class="field @error('fullname', 'updateProfileInformation') field--error @enderror">
  <x-hearth-label for="fullname" :value="__('Full Name')" />
  <x-hearth-input name="fullname" required :value="old('fullname', $user->fullname ?? '')" bag="updateProfileInformation" />
  <x-hearth-error for="fullname" bag="updateProfileInformation" />
</div>
```
