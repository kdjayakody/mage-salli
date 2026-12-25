# මගේ සල්ලි (Mage Salli)

A simple Sinhala budget app in a single HTML file. Track monthly income and expenses, see your balance, and view spending by category. Data is saved in the browser.

මාසෙට එන සල්ලි, යන සල්ලි එක තැනක.

**Live demo:** [https://kdjayakody.github.io/mage-salli/](https://kdjayakody.github.io/mage-salli/)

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
- Works as a static page on GitHub Pages, from a local web server, or by opening `index.html` directly.

## Use the live demo

1. Open [https://kdjayakody.github.io/mage-salli/](https://kdjayakody.github.io/mage-salli/) in a browser.
2. Choose **වියදමක්** (expense) or **ආදායමක්** (income).
3. Enter a description, an amount in rupees, and a category, then tap **එකතු කරන්න**.
4. Check the balance card, the category bars, and the transaction list.
5. Delete a row with **×** if you added it by mistake.

The live demo stores data only in **this browser**, on **this device**. It does not create an account, sync across devices, or send entries to a server. Clearing site data for `kdjayakody.github.io` removes the saved transactions. A private/incognito window keeps data only until that window is closed.

## Run offline locally

You do not need a network connection after you have the files.

1. Download or clone this repository.
2. Open `index.html` in a web browser, **or** serve the folder locally:

```bash
git clone https://github.com/kdjayakody/mage-salli.git
cd mage-salli
python3 -m http.server 8000
```

Then visit [http://localhost:8000/](http://localhost:8000/).

Opening the file directly (`file://`) also works. A local server is useful if your browser restricts `localStorage` for `file://` pages.

Local data stays in the browser profile you used. It is separate from the live GitHub Pages demo.

## Notes

- This is a Beta personal tracker, not accounting software.
- Amounts are stored as entered; the page formats them as Sri Lankan Rupees.
- Sample transactions appear only when this browser has no saved `mage-salli-v1` data yet.

## License

This project is licensed under the [MIT License](LICENSE).
