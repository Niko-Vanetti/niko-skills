---
name: web-scraper
description: "Web Scraper. Build reliable web scrapers using Python (BeautifulSoup, Playwright), handle anti-bot measures, and structure extracted data. Usar cuando: Use when scraping websites, extracting structured data from web pages, or automating browser interactions."
---

# Web Scraper

## Purpose
Build reliable web scrapers using Python (BeautifulSoup, Playwright), handle anti-bot measures, and structure extracted data.

## Trigger
Use when scraping websites, extracting structured data from web pages, or automating browser interactions.

## Behavior

### Tool Selection
```
Static HTML (no JavaScript required)
→ requests + BeautifulSoup — fast, simple, no browser needed

JavaScript-heavy (SPA, dynamic content)
→ Playwright (Python or Node.js) — full browser automation

Large scale / anti-bot measures
→ Scrapy + scrapy-playwright — framework with middlewares

API available?
→ Always use the API if one exists — faster and more stable
```

### BeautifulSoup Pattern
```python
import requests
from bs4 import BeautifulSoup
import time
import random

def scrape_page(url: str) -> dict:
    headers = {
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
        "Accept-Language": "en-US,en;q=0.9",
    }
    
    response = requests.get(url, headers=headers, timeout=30)
    response.raise_for_status()
    
    soup = BeautifulSoup(response.text, "html.parser")
    
    # CSS selector
    title = soup.select_one("h1.product-title")?.get_text(strip=True)
    
    # Find by attribute
    price = soup.find("span", {"data-testid": "price"})?.get_text(strip=True)
    
    # Find all
    links = [a["href"] for a in soup.select("a.product-link") if a.get("href")]
    
    return {"title": title, "price": price, "links": links}

def scrape_with_delay(urls: list[str], min_delay: float = 1.0, max_delay: float = 3.0):
    results = []
    for url in urls:
        results.append(scrape_page(url))
        time.sleep(random.uniform(min_delay, max_delay))  # Be respectful
    return results
```

### Playwright Pattern (JavaScript sites)
```python
from playwright.sync_api import sync_playwright

def scrape_dynamic(url: str) -> str:
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        context = browser.new_context(
            user_agent="Mozilla/5.0...",
            viewport={"width": 1920, "height": 1080}
        )
        page = context.new_page()
        
        page.goto(url, wait_until="networkidle")
        
        # Wait for element
        page.wait_for_selector(".product-grid", timeout=10000)
        
        # Extract data
        products = page.evaluate("""
            () => Array.from(document.querySelectorAll(".product-card")).map(el => ({
                name: el.querySelector(".name")?.textContent?.trim(),
                price: el.querySelector(".price")?.textContent?.trim(),
            }))
        """)
        
        browser.close()
        return products
```

### Saving Scraped Data
```python
import csv, json
from pathlib import Path

# JSON
Path("output.json").write_text(json.dumps(data, indent=2, ensure_ascii=False))

# CSV
with open("output.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=data[0].keys())
    writer.writeheader()
    writer.writerows(data)
```

## Rules
- Always check robots.txt before scraping
- Add delays between requests (1-3 seconds minimum)
- Respect rate limits — don't hammer servers
- Cache scraped data — don't re-scrape what you already have
- If a site's ToS prohibits scraping, don't do it
