# Convert

**Core module** · **Toolbar tab:** Clean · **Inputs:** 1 · **Outputs:** 1

Turns text fields into numbers so they can be used in models.

## Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | Any table |
| Out 1 | Data | The same rows, with each chosen text field replaced by numbers, and its original text next to it where Label is on |

## Settings

Each text field from the last run is listed with these buttons:

| Setting | Options | Default |
|---|---|---|
| Codes | Give each value a whole number by its place in an order you set | Off |
| Number | Read text that holds numbers | Off |
| Label | Also keep the original text as a new field | Off |
| Edit | Set the order of the codes and the label field's name | |
| Start at | 1 / 0: the first code | 1 |

## Codes

Each value gets a whole number by its place in the order, lowest first. For education you might order `GCSE`, `A level`, `Degree` to code them 1, 2 and 3.

In **Edit**, move values up and down, or use **A-Z**, **Reverse** and **Clear**. New values start in A-Z order. **Back** returns to the main panel.

Coded fields make a good Y for [Ologit](Ordered#ologit) and [Oprobit](Ordered#oprobit).

## Number

Reads text such as `1,250`, `£3.50` or `45%`, ignoring commas, spaces, currency signs (£ $ €) and %. Values that still aren't numbers become missing, and the panel says how many.

## Label

Keeps the original text as a new field next to the converted one, called like `education_label`. Rename it in the box on the field's Edit panel.

## Notes

- The converted fields keep their names, and missing values stay missing.
- You don't need Convert to put a text field in a regression as dummies: OLS, Logit and the other models do that themselves. Use Codes when the order matters, or Number when the text is really a number.

## See also

[[Gen]] · [[Input Data]]
