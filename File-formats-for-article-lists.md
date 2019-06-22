The [[SharedDatabase|shared database]] supports [several file formats][sharedlists-formats] for automatic article synchronization via FTP or e-mail. Alternatively, the foodsoft [can parse][foodsoft-format-implementation-foodsoft] manually uploaded article lists from files that match the [foodsoft format](#user-content-format-foodsoft).

[sharedlists-formats]: https://github.com/foodcoops/sharedlists/blob/master/lib/article_import.rb#L8 
[foodsoft-format-implementation-foodsoft]: https://github.com/foodcoops/foodsoft/blob/master/lib/foodsoft_file.rb#L4
[foodsoft-format-implementation-sharedlists]: https://github.com/foodcoops/sharedlists/blob/master/lib/article_import/foodsoft.rb#L3

## Format: BNN3

See https://n-bnn.de/sites/default/dateien/bilder/Downloads/BNN-3-Schnittstelle_01_04_2011.pdf.



## Format: foodsoft

Simple spreadsheet file. Excel (xls, xlsx) and OpenOffice (ods) spreadsheets are accepted, as well as comma-separated files (csv, columns separated by ";" with utf-8 encoding). Only the first sheet will be imported, and columns must be in the following order:

| Status | Order number | Name         | Note    | Manufacturer | Origin | Unit   | Price (net) | VAT | Deposit | Unit quantity | (Reserved) | (Reserved) | Category |
| -      | -            | -            | -       | -            | -      | -      | -           | -   | -       | -             | -          | -          | -        |
|        | 1234A        | Walnuts      |         | Nuttyfarm    | CA     | 500&nbsp;gr | 8.90        | 7   | 0       | 6             |            |            | Nuts     |
| x      | 4321Z        | Tomato juice | Organic | Brownfields  | IN     | 1.5&nbsp;l  | 4.35        | 7   | 0       | 1             |            |            | Juices   |
|        | 4322Q        | Tomato juice | Organic | Greenfields  | TR     | 1.2&nbsp;l  | 4.02        | 7   | 0       | 2             |            |            | Juices   |

The rows shown here are examples. When there is an "x" in the first column, the article is outlisted and will be removed. This allows you to edit the spreadsheet and quickly remove many articles at once, for example when articles become unavailable with the supplier. The category will be matched to your Foodsoft category list (both by category name and import names).

You should double-check if the decimal separator of your choice (example: 1.5&nbsp;l vs. 1,5&nbsp;l) is correctly handled.

See also the well readable [implementation in sharedlists][foodsoft-format-implementation-sharedlists] or [in foodsoft][foodsoft-format-implementation-foodsoft].

## Other formats

There are more formats, but there is no documentation available yet. See the [sharedlists source code][sharedlists-formats] for a list of all its supported formats.