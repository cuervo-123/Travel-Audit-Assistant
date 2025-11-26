# Travel Audit Assistant — Tech Blue+ (GitHub Pages)

A **100% static** Travel Audit Assistant for **Gaven’s company**, ready to publish on **GitHub Pages**.

## What’s included (Plus)
- ✦ **Theme Toggle**: Dark / Dark+ (persisted per browser).  
- ✦ **Cuervo‑Inc Signature**: fixed badge in the bottom-left corner.  
- ✦ **Sample CSV download buttons**: `expenses.csv` and `trips.csv`.  
- ✦ Fully English UI & PDF.

## How to use
1. Open `index.html` locally or publish it to GitHub Pages.
2. Go to **Ingestion** and upload your CSVs (or download the samples).
3. Adjust **Rules** (JSON) if needed.
4. Review the **Dashboard** and **Findings**.
5. In **Reports**, click **Generate PDF** (jsPDF, 100% local).

## Publish on GitHub Pages
1. Create a repo (e.g., `travel-audit-assistant-techblue-plus`).  
2. Upload files to the **repo root**:
   - `index.html`, `styles.css`, `app.js`
   - `assets/logo.svg`
   - `README.md`
3. In GitHub → **Settings → Pages** → *Deploy from a branch* → `main` (root).  
4. Open the public URL and share it with your team.

## Suggested CSV headers
**expenses.csv**
```
id,trip_id,category,amount,currency,date,vendor,invoice_id,justification_url,approved,nights,flight_class
```
**trips.csv**
```
id,employee,destination,start_date,end_date,flight_class,booked_fare
```

> The app also tolerates some Spanish field names (`rubro`, `monto`, `factura_id`, `noches`, `clase_vuelo`, `aprobado`) to ease transition.

## Rules included
- `HOTEL_CAP`: USD per-night limit for **hotel** category (`nights` used).  
- `FLIGHT_CLASS`: allowed economy classes; exception if `approved=true`.  
- `DUPLICATE_INVOICE`: detects repeated `invoice_id`.

## License
MIT
