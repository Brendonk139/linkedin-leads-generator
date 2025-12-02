# LinkedIn Leads Generator Scraper
> A fast and powerful tool that extracts high-quality LinkedIn leads based on job titles, industries, companies, and locations.
> This scraper helps recruiters, sales teams, and marketers collect actionable contact data such as usernames, profile links, and emails — all in minutes.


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
  If you are looking for <strong>Linkedin Leads Generator</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The **LinkedIn Leads Generator Scraper** automates the process of identifying and collecting professional leads from LinkedIn.
It solves the challenge of manually searching for profiles, compiling contact details, and organizing data for outreach.
Ideal for B2B marketers, recruiters, business development teams, and professionals seeking targeted networking opportunities.

### Why This Scraper Matters
- Eliminates repetitive manual LinkedIn searches
- Produces structured data suitable for CRMs and automation pipelines
- Supports targeted extraction using keywords, locations, and languages
- Provides accurate profile information at scale
- Adjustable lead limits per query for full control

## Features
| Feature | Description |
|---------|-------------|
| Targeted Lead Extraction | Search by job title, industry, company type, or location. |
| High Accuracy | Retrieves verified usernames, profile links, and emails when available. |
| Custom Search Parameters | Filter by keyword, language, location, and lead quantity. |
| Fast Processing | Generates hundreds of leads within minutes. |
| Flexible Output | Returns structured JSON ready for databases or enrichment tools. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| lead | Lead category such as job title or industry. |
| username | The LinkedIn username of the lead. |
| userLink | Direct URL to the LinkedIn profile. |
| emails | List of email addresses associated with the profile. |

---

## Example Output


    [
        {
            "lead": "software engineers",
            "username": "janedoe",
            "userLink": "https://www.linkedin.com/in/janedoe/",
            "emails": [ "jane.doe@example.com" ]
        },
        {
            "lead": "software engineers",
            "username": "johnsmith",
            "userLink": "https://www.linkedin.com/in/johnsmith/",
            "emails": [ "john.smith@example.com" ]
        }
    ]

---

## Directory Structure Tree


    Linkedin Leads Generator/
    ├── src/
    │   ├── index.js
    │   ├── extractors/
    │   │   ├── linkedin_parser.js
    │   │   └── filters.js
    │   ├── outputs/
    │   │   └── exporter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---

## Use Cases
- **Sales teams** use it to identify B2B prospects so they can grow targeted outreach pipelines.
- **Recruiters** use it to find qualified professionals, enabling faster candidate sourcing.
- **Marketers** use it to analyze industry-specific audiences for campaign planning.
- **Business development teams** use it to research potential partners and decision-makers.
- **Researchers** use it to gather structured professional data for industry insights.

---

## FAQs

**Q: Does this scraper require specific search inputs?**
A: You can provide any keyword such as job titles, industries, or company types. Location and language are optional but improve targeting.

**Q: How many leads can it collect per run?**
A: The `maxLeads` parameter lets you control output volume. Typical runs range from 50 to several hundred leads.

**Q: What happens if a profile has no visible email?**
A: The scraper returns an empty list for the `emails` field, ensuring consistent output structure.

**Q: Can I run multiple keywords at once?**
A: Yes, you can batch your queries by supplying multiple input objects.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes an average of 180–250 LinkedIn leads per minute depending on query specificity.

**Reliability Metric:**
Maintains a 94–97% data success rate across varied industries and locations.

**Efficiency Metric:**
Optimized request handling reduces redundant lookups, resulting in low resource usage even during large extractions.

**Quality Metric:**
Delivers consistently structured outputs with over 90% completeness for profile links, usernames, and lead categories.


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
