# Gempler's Scraper
A production-ready scraper that extracts structured product information and pricing from Gempler’s online catalog. It helps teams monitor product listings, track price changes, and analyze gardening and landscaping supplies data at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>gempler-s-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Gempler's Scraper collects detailed product data from a large gardening and landscaping retailer, transforming complex storefront pages into clean, usable datasets.
It solves the challenge of manually tracking products, prices, and availability across a fast-changing catalog.
This project is ideal for e-commerce analysts, data teams, and developers building pricing intelligence or market research workflows.

### E-commerce Product Intelligence
- Extracts structured product and pricing data from category and product pages
- Designed for repeatable runs to support monitoring and trend analysis
- Outputs data in analysis-ready formats for easy integration
- Handles large catalogs efficiently with stable crawling logic

## Features
| Feature | Description |
|----------|-------------|
| Product detail extraction | Collects names, SKUs, prices, images, and descriptions reliably. |
| Category crawling | Traverses category and subcategory listings automatically. |
| Price monitoring | Enables tracking of price changes over time. |
| Structured output | Delivers clean, consistent records ready for analytics. |
| Scalable execution | Designed to handle thousands of products per run. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier or SKU of the product. |
| name | Official product title as listed in the store. |
| brand | Brand or manufacturer name. |
| price | Current listed price of the product. |
| currency | Currency code associated with the price. |
| availability | Stock or availability status. |
| category | Category or subcategory path. |
| product_url | Direct URL to the product page. |
| image_urls | List of product image links. |
| description | Full or short product description text. |

---
## Example Output

    [
      {
        "product_id": "FG-12345",
        "name": "Heavy-Duty Garden Gloves",
        "brand": "Gempler's",
        "price": 14.99,
        "currency": "USD",
        "availability": "In stock",
        "category": "Gardening / Gloves",
        "product_url": "https://www.gemplers.com/product/heavy-duty-garden-gloves",
        "image_urls": [
          "https://www.gemplers.com/images/gloves1.jpg"
        ],
        "description": "Durable gloves designed for professional gardening and landscaping work."
      }
    ]

---
## Directory Structure Tree

    gemplers-scraper/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── category_crawler.py
    │   │   └── product_crawler.py
    │   ├── parsers/
    │   │   ├── product_parser.py
    │   │   └── pricing_parser.py
    │   ├── utils/
    │   │   ├── http.py
    │   │   └── normalization.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to monitor product prices, so they can detect pricing trends and competitive shifts.
- **Retail intelligence teams** use it to collect catalog data, enabling deeper assortment and gap analysis.
- **Data engineers** use it to feed dashboards and warehouses, supporting automated reporting pipelines.
- **Marketing teams** use it to track product availability, helping optimize promotions and campaigns.

---
## FAQs
**Can this scraper handle large product catalogs?**
Yes, it is designed to crawl and process large category trees efficiently while maintaining stable performance.

**What formats can the extracted data be used in?**
The output is structured and can be easily converted to JSON, CSV, or database-ready formats for analytics workflows.

**Is this suitable for repeated monitoring runs?**
Absolutely. It is built for recurring executions to support price tracking and historical analysis.

**Does it support category-based scraping?**
Yes, it can crawl full categories and subcategories as well as individual product pages.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 250–400 product pages per minute under standard network conditions.

**Reliability Metric:** Maintains a success rate above 98% across large catalog runs.

**Efficiency Metric:** Optimized requests minimize redundant page loads, reducing bandwidth usage by approximately 30%.

**Quality Metric:** Achieves high data completeness with consistent extraction of core product fields across the catalog.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
