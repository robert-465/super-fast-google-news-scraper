# Super Fast Google News Scraper
This tool delivers rapid and reliable extraction of the latest Google News articles from the past 24 hours. It captures direct article links, metadata, and source details with high efficiency. Designed for speed and precision, this Google News scraper helps researchers, analysts, and developers stay updated with real-time news coverage.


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
  If you are looking for <strong>Super Fast Google News Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The scraper retrieves fresh news articles published within the last 24 hours, ensuring that results reflect actual article publication times rather than Google News indexing time.
It is ideal for journalists, data professionals, analysts, and developers who need timely, structured news data.

### Why Fast, Accurate News Extraction Matters
- Ensures only genuinely fresh content is included, not outdated indexed items.
- Captures direct links to original articles for reliable referencing.
- Supports large-scale keyword-based monitoring.
- Helps automate research workflows.
- Reduces manual browsing time significantly.

## Features
| Feature | Description |
|---------|-------------|
| 24-hour article filtering | Retrieves only articles published within the last 24 hours based on the article’s true published timestamp. |
| Direct article link extraction | Provides clean URLs to the original news sources without redirection noise. |
| Adjustable memory settings | Allows modifying memory allocation to avoid OOM errors during heavy queries. |
| Keyword-based search | Accepts multiple keywords to fetch relevant articles at scale. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| keyword | The query keyword used to retrieve the article. |
| title | Title of the news article. |
| link | Direct URL to the article. |
| source | The publication or website name. |
| published | ISO timestamp of when the article was published. |
| domain | Domain name of the article’s source. |
| image | URL of the article’s featured image (if available). |

---

## Example Output


    [
      {
        "keyword": "climate change",
        "title": "WASH considerations in key national climate change policies",
        "link": "https://www.graphic.com.gh/news/general-news/ghana-news-wash-considerations-in-key-national-climate-change-policies.html",
        "source": "Graphic Online",
        "published": "2024-03-25T06:50:08Z",
        "domain": "www.graphic.com.gh",
        "image": "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcSVaL97MoMZsWxSwZF9d0e-j0AgCxbyA8FVeEajWEGoT5U-cdq2PZXb0gQ0ojaAR0rhKvlNu_V0H7T9f9EAVY4"
      },
      {
        "keyword": "climate change",
        "title": "CCC: NAP 'critical enabler' to achieve global climate resilience goals",
        "link": "https://www.pna.gov.ph/articles/1221487",
        "source": "pna.gov.ph",
        "published": "2024-03-25T08:30:28Z",
        "domain": "www.pna.gov.ph",
        "image": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRddlSmo-XGkLqnPAuiR52MYJMYCmgEbLiZHbIyUF8s8kzcwDUv2k7znq4bEC9Qe1ojHd9YTNgGfL2JzpNMGOw"
      },
      {
        "keyword": "climate change",
        "title": "Climate Change Research Grant Recipients Announced",
        "link": "https://www.looppng.com/png-news/climate-change-research-grant-recipients-announced-125348",
        "source": "Loop PNG",
        "published": "2024-03-25T01:55:00Z",
        "domain": "www.looppng.com",
        "image": "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcQtHfHISgSnHZGwE9JW0Yd77MYGG_ETGqfyT1OpO3nsp5Q3XVYqKiAHqk_i7rQHA32Xpm2oLk5izxNh8MVZrL8"
      }
    ]

---

## Directory Structure Tree


    Super Fast Google News Scraper/
    ├── src/
    │   ├── index.js
    │   ├── utils/
    │   │   ├── parser.js
    │   │   └── time_filter.js
    │   ├── services/
    │   │   └── news_fetcher.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── package.json
    ├── package-lock.json
    └── README.md

---

## Use Cases
- **Analysts** use it to track fast-moving news topics, so they can respond quickly with insights or reports.
- **Journalists** use it to monitor breaking stories, so they can discover leads in real time.
- **Researchers** use it to gather structured datasets, so they can analyze trending topics efficiently.
- **Developers** integrate it into automated pipelines, so they can power news dashboards and monitoring tools.
- **Businesses** use it to track brand mentions, so they can stay ahead of reputation-impacting events.

---

## FAQs

**Q: How fresh is the data returned?**
A: Only articles published within the last 24 hours (based on true article publication time) are included, ensuring genuinely up-to-date content.

**Q: Can I run searches for multiple keywords at once?**
A: Yes, you can provide an array of keywords, and the scraper returns results grouped by each term.

**Q: What if I need to scrape a very large volume of articles?**
A: You can increase the memory allocation to prevent performance issues and ensure stable execution.

**Q: Does it return clean, direct article links?**
A: Yes, the scraper always provides the actual source URL, not Google’s redirect links.

---

## Performance Benchmarks and Results
**Primary Metric:** Capable of extracting dozens of fresh articles per keyword within seconds, depending on query volume.
**Reliability Metric:** Maintains a high completion success rate with stable keyword-based searches.
**Efficiency Metric:** Memory usage stays optimized even during large multi-keyword queries when configured properly.
**Quality Metric:** Achieves strong data completeness with highly accurate published timestamps and source metadata.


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
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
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
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
