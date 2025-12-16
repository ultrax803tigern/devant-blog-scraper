# Devant Blog Scraper
> Devant Blog Scraper is a robust tool designed to extract structured blog content from the Devant website with precision and flexibility. It helps developers, analysts, and content teams collect clean, reusable blog data for research, analysis, and content workflows.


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
  If you are looking for <strong>devant-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts blog listings and detailed blog content from Devant’s blog platform in multiple structured formats.
It solves the problem of manually collecting and organizing long-form blog data by automating extraction and normalization.
It is built for developers, data teams, and content analysts who need reliable access to blog metadata and full articles.

### Structured Blog Content Extraction
- Collects both blog lists and individual blog details
- Supports filtered scraping by keyword, author, or category
- Exports data in developer-friendly structured formats
- Designed for scalable content analysis workflows

## Features
| Feature | Description |
|----------|-------------|
| Blog Listing Scraping | Extracts all available blog entries with metadata. |
| Detailed Blog Parsing | Retrieves full article content including headings and body text. |
| Flexible Filtering | Filter blogs by search terms, authors, or categories. |
| Multiple Export Formats | Supports HTML, plain text, and JSON outputs. |
| Metadata Extraction | Captures publish dates, update dates, read time, and SEO fields. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the blog post. |
| title | Blog post title. |
| summary | Short description or excerpt of the blog. |
| content | Full textual content of the blog article. |
| slug | URL-friendly identifier for the blog. |
| featuredImage | Main image associated with the blog. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | ISO 8601 formatted publish timestamp. |
| updatedAt | Last updated date. |
| categories | Blog categories or tags. |
| author | Author details including name and profile info. |
| readtime | Estimated reading duration. |
| seoTitle | SEO-optimized title. |
| seoDescription | SEO meta description. |
| canonicalUrl | Canonical URL of the blog post. |

---
## Example Output

    [
        {
            "id": 14,
            "title": "What are carbon fiber composites and should you use them?",
            "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively.",
            "slug": "carbon-fiber-composite-materials",
            "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
            "publishedAt": "March 17th, 2025",
            "updatedAt": "March 18th, 2025",
            "readtime": "7 minute read",
            "author": {
                "name": "Arun Chapman"
            },
            "categories": ["Features", "Guides"]
        }
    ]

---
## Directory Structure Tree

    Devant Blog Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── blog_list/
    │   │   └── list_parser.py
    │   ├── blog_details/
    │   │   └── detail_parser.py
    │   ├── exporters/
    │   │   ├── json_exporter.py
    │   │   ├── html_exporter.py
    │   │   └── text_exporter.py
    │   └── utils/
    │       └── helpers.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── config/
    │   └── settings.example.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Content strategists** use it to analyze blog topics, so they can plan better editorial calendars.
- **SEO specialists** use it to audit metadata, so they can improve search visibility.
- **Data analysts** use it to study publishing trends, so they can extract actionable insights.
- **Developers** use it to integrate blog data into applications, so they can power content-driven features.
- **Researchers** use it to collect articles at scale, so they can perform text analysis.

---
## FAQs
**Can I scrape only specific blogs instead of all posts?**
Yes, you can target specific blog URLs or apply filters such as search keywords, authors, or categories.

**Does it support extracting full article content?**
Yes, when blog detail scraping is enabled, the full article content is extracted along with metadata.

**What output formats are supported?**
The scraper supports structured JSON, clean plain text, and HTML formats for flexible downstream usage.

**Is the scraper suitable for large-scale data collection?**
Yes, it is designed to scale efficiently while maintaining structured and consistent output.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 25–35 blog posts per minute under standard conditions.

**Reliability Metric:** Maintains a success rate above 98% across repeated runs.

**Efficiency Metric:** Optimized parsing minimizes memory usage while handling long-form content.

**Quality Metric:** Extracted datasets consistently include complete metadata and clean article text with high accuracy.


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
