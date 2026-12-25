# මගේ සල්ලි (Mage Salli)

A simple Sinhala budget app in a single HTML file. Track monthly income and expenses, see your balance, and view spending by category. Data is saved in the browser.

මාසෙට එන සල්ලි, යන සල්ලි එක තැනක.

## Features

- Balance card showing the remaining balance (ඉතුරු වෙලා තියෙන්නෙ), total income (ආදායම) and total expenses (වියදම) in Sri Lankan Rupees.
- Add an expense (වියදමක්) or income (ආදායමක්) with a description, amount and category.
- Categories: කෑම, ප්‍රවාහනය, බිල්පත්, අධ්‍යාපනය, විනෝදය, පඩිය, වෙනත්.
- Bar chart of expenses by category (වියදම් වර්ග අනුව), sorted from highest to lowest.
- Transaction list (ගනුදෙනු) showing the newest entries first, with category and date.
- Delete a transaction with the × button.
- Saves to `localStorage` (key `mage-salli-v1`), so entries stay after reloading the page.
- Starts with a few sample transactions the first time it is opened.
- Mobile-friendly layout. Marked as Beta in the page title.

## Tech stack

- Plain HTML, CSS and JavaScript. No build step and no dependencies.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a web browser.

## License

This project is licensed under the [MIT License](LICENSE).
