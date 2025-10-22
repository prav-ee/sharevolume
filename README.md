# SEC Company Shares Outstanding Data Viewer

This is a single-page web application that fetches and displays the maximum and minimum outstanding common stock shares for a given company (identified by its CIK - Central Index Key) from the SEC's XBRL data API.

## Features

*   **Dynamic CIK Input**: View data for a specific company by appending `?CIK=<your_cik_here>` to the URL.
*   **Filtering**: Only displays share data for fiscal years greater than 2020.
*   **Max/Min Values**: Clearly highlights the highest and lowest outstanding share values within the filtered data.
*   **Responsive Design**: Built with Tailwind CSS for a modern, mobile-friendly interface.
*   **CORS Handling**: Utilizes a reverse proxy (AIPipe) to bypass browser Cross-Origin Resource Sharing restrictions when fetching data directly from the SEC API.

## Getting Started

### Default View

Open `index.html` in your web browser. By default, it will display data for **CMS Energy (CIK: 0000811156)**.

### Viewing Data for a Specific Company

To view data for a different company, append a `CIK` query parameter to the URL.

**Example:**
To see data for Apple Inc. (CIK: 0000320193), open the following URL in your browser:
`index.html?CIK=0000320193`

The application will automatically fetch and display the relevant data without requiring a page reload.

## Project Structure

*   `index.html`: The main and only HTML file containing all application logic (HTML, CSS via Tailwind CDN, JavaScript).
*   `README.md`: This file.
*   `LICENSE`: The MIT License for this project.
*   `uid.txt`: (Mentioned in the prompt as an attachment to be committed, not referenced in code.)

## Technical Details

*   **Data Source**: SEC XBRL API (`https://data.sec.gov/api/xbrl/companyconcept/CIK<CIK>/dei/EntityCommonStockSharesOutstanding.json`).
*   **Styling**: Tailwind CSS (via CDN).
*   **JavaScript**: Vanilla JavaScript for data fetching, processing, and DOM manipulation.
*   **Proxy**: AIPipe (`https://api.allinonereverseproxy.com/`) is used to proxy requests to the SEC API, ensuring compatibility with client-side browser security policies (CORS).
*   **User-Agent**: A descriptive User-Agent header is set in compliance with SEC API guidelines.

## Development

This is a self-contained single-file application. No build steps are required. Simply open `index.html` in a modern web browser.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
