# RuleConditionValue2

The value to compare with. Scores are 0 to 1, so 80% is `0.8`; fields with `format: integer` are plain counts. Use a list with `in` and `not_in`.


## Supported Types

### `string`

```php
/**
* @var string
*/
string $value = /* values here */
```

### `float`

```php
/**
* @var float
*/
float $value = /* values here */
```

### `bool`

```php
/**
* @var bool
*/
bool $value = /* values here */
```

### `array`

```php
/**
* @var array<string|float>
*/
array $value = /* values here */
```

