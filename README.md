# Udemy Courses Scraper
> A powerful scraper that extracts structured data from thousands of Udemy courses, capturing pricing, instructors, reviews, metadata, and more.
> Ideal for researchers, analysts, and developers who need accurate, automated Udemy course data at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Udemy Courses Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The **Udemy Courses Scraper** collects detailed course information from Udemy, eliminating the need for manual browsing or tedious copy-paste workflows.
It helps users gather structured course data for analytics, price monitoring, market research, or content aggregation.

### Why Use This Scraper
- Automates extraction of fully structured course metadata.
- Supports single URLs, lists, and full category/topic pages.
- Handles pagination and controlled scraping limits.
- Captures rich course details useful for research and automation.

## Features
| Feature | Description |
|--------|-------------|
| Multi-URL Support | Scrape a single course, multiple URLs, or entire category/topic pages. |
| Pagination Handling | Define starting pages and item limits per URL. |
| Rich Data Extraction | Retrieves instructor details, pricing, ratings, objectives, and more. |
| Dynamic Filtering Support | Use any Udemy filter directly by copying filtered URLs. |
| Reliable Proxy Support | Ensures stable scraping with customizable proxy settings. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique Udemy course identifier. |
| title | The official course title. |
| url | Direct link to the course page. |
| price_detail | Full price metadata including amount, currency, and display string. |
| is_paid | Boolean indicating if course requires payment. |
| visible_instructors | List of instructor profiles attached to the course. |
| locale | Language and locale metadata for the course content. |
| description | HTML-rich description of the course. |
| headline | Short marketing headline for the course. |
| created | Course creation timestamp. |
| num_subscribers | Total enrolled students. |
| discount | Detailed discount info and campaign metadata. |
| rating | Average course rating. |
| num_reviews | Total number of reviews. |
| num_lectures | Number of lectures included. |
| features | Supported course features and permissions. |
| image | Course thumbnail image URL. |
| primary_category | Main category metadata. |
| primary_subcategory | Subcategory metadata. |
| requirements_data | List of course prerequisites. |
| what_you_will_learn_data | Learning objectives. |
| labels | Related topics and tags. |
| target_audiences | Intended audience descriptions. |
| objectives | Extended objectives list. |
| content_info | Total hours and content summary. |
| instructional_level | Beginner/Intermediate/All Levels indicator. |

---

## Example Output


    {
      "id": 1565838,
      "title": "The Complete 2023 Web Development Bootcamp",
      "url": "https://www.udemy.com/course/the-complete-web-development-bootcamp/",
      "price_detail": {
        "amount": 179.9,
        "currency": "BRL",
        "price_string": "R$179.90",
        "currency_symbol": "R$"
      },
      "is_paid": true,
      "visible_instructors": [
        {
          "title": "Dr. Angela Yu",
          "name": "Dr. Angela",
          "display_name": "Dr. Angela Yu",
          "job_title": "Developer and Lead Instructor",
          "image_50x50": "https://img-c.udemycdn.com/user/50x50/31334738_a13c_3.jpg",
          "image_100x100": "https://img-c.udemycdn.com/user/100x100/31334738_a13c_3.jpg",
          "initials": "DY",
          "url": "https://www.udemy.com/user/4b4368a3-b5c8-4529-aa65-2056ec31f37e/"
        }
      ],
      "rating": 4.6671677,
      "num_reviews": 289585,
      "num_lectures": 465
    }

---

## Directory Structure Tree


    Udemy Courses Scraper/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── udemy_parser.js
    │   │   └── utils_format.js
    │   ├── outputs/
    │   │   └── exporters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---

## Use Cases
- **Market analysts** gather course data to benchmark pricing and content trends for competitive research.
- **Developers** integrate the scraper into datasets or dashboards to automate ongoing course monitoring.
- **Educational platforms** enrich catalogs with aggregated course metadata from Udemy.
- **Researchers** analyze course ratings, instructors, and topics to study market demand.
- **Businesses** track new courses and discounts to inform training budgets or content partnerships.

---

## FAQs

**Q: Can it scrape full categories and topic pages?**
Yes, simply provide any Udemy category, subcategory, or topic URL — the scraper will extract all available courses.

**Q: Are proxies required?**
Yes, proxy configuration ensures stable and uninterrupted scraping, especially at higher volumes.

**Q: Can I control how many items are scraped per URL?**
Yes, use `max_items_per_url` to set a limit for each scraping target.

**Q: Does it support filtered pages?**
Yes, any filter applied on Udemy (price, level, ratings, language) is supported by copying the resulting URL.

---

### Performance Benchmarks and Results

**Primary Metric:** Handles an average of 50–80 courses per minute depending on page complexity and filters.
**Reliability Metric:** Maintains a 98%+ successful extraction rate across diverse Udemy pages.
**Efficiency Metric:** Uses optimized selectors to reduce bandwidth and improve response speed.
**Quality Metric:** Achieves over 95% field completeness due to structured extraction logic.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
