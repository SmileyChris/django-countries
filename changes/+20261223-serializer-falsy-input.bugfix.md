Fix `CountryField` serializer field accepting falsy values (such as `0`, `[]` or a dict without a `code`) as blank instead of reporting an invalid choice.
