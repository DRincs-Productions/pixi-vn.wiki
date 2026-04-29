[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / SYSTEM\_RESERVED\_STORAGE\_KEYS

# Variable: SYSTEM\_RESERVED\_STORAGE\_KEYS

> `const` **SYSTEM\_RESERVED\_STORAGE\_KEYS**: `object`

Defined in: [src/constants.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/constants.ts#L42)

## Type Declaration

### ADD\_NEXT\_DIALOG\_TEXT\_INTO\_THE\_CURRENT\_DIALOG\_FLAG\_KEY

> **ADD\_NEXT\_DIALOG\_TEXT\_INTO\_THE\_CURRENT\_DIALOG\_FLAG\_KEY**: `string` = `"___glue___"`

This variable is used to add the next dialog text into the current dialog memory.
This value was added to introduce Ink Glue functionality https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#glue

### ALL\_CHOICES\_MADE\_KEY

> **ALL\_CHOICES\_MADE\_KEY**: `string` = `"choices:made"`

The key of a list of all choices that have been made during the progression of the steps.

### CHARACTER\_CATEGORY\_KEY

> **CHARACTER\_CATEGORY\_KEY**: `string` = `"character"`

The key of the characters memory

### CURRENT\_DIALOGUE\_MEMORY\_KEY

> **CURRENT\_DIALOGUE\_MEMORY\_KEY**: `string` = `"dialogue"`

The key of the current dialogue memory

### CURRENT\_INPUT\_INFO\_MEMORY\_KEY

> **CURRENT\_INPUT\_INFO\_MEMORY\_KEY**: `string` = `"input:info"`

The key of the current input info

### CURRENT\_INPUT\_VALUE\_MEMORY\_KEY

> **CURRENT\_INPUT\_VALUE\_MEMORY\_KEY**: `string` = `"input:value"`

The key of the input memory. This value can be read by pixi-vn json importer

### CURRENT\_MENU\_OPTIONS\_MEMORY\_KEY

> **CURRENT\_MENU\_OPTIONS\_MEMORY\_KEY**: `string` = `"choice:options"`

The key of the current menu options memory

### CURRENT\_STEP\_TIMES\_COUNTER\_KEY

> **CURRENT\_STEP\_TIMES\_COUNTER\_KEY**: `string` = `"label:history"`

The key of the current step times counter.
This value was added to introduce Ink Sequences, cycles and other alternatives https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#sequences-cycles-and-other-alternatives

### LAST\_DIALOGUE\_ADDED\_IN\_STEP\_MEMORY\_KEY

> **LAST\_DIALOGUE\_ADDED\_IN\_STEP\_MEMORY\_KEY**: `string` = `"dialogue:step_counter"`

The key of step counter of the current dialogue memory

### LAST\_INPUT\_ADDED\_IN\_STEP\_MEMORY\_KEY

> **LAST\_INPUT\_ADDED\_IN\_STEP\_MEMORY\_KEY**: `string` = `"input:step_counter"`

The key of the last input added in the step memory

### LAST\_MENU\_OPTIONS\_ADDED\_IN\_STEP\_MEMORY\_KEY

> **LAST\_MENU\_OPTIONS\_ADDED\_IN\_STEP\_MEMORY\_KEY**: `string` = `"choice:step_counter"`

The key of the last menu options added in the step memory

### LAST\_STEP\_GLUED

> **LAST\_STEP\_GLUED**: `string` = `"glue:last_step"`

The key of the last dialogue step glued in the step memory

### OPENED\_LABELS\_COUNTER\_KEY

> **OPENED\_LABELS\_COUNTER\_KEY**: `string` = `"label:opened"`

The key of a list of all labels that have been opened during the progression of the steps.
