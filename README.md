[Greenhouse](https://apify.com/dlandberg/greenhouse?fpr=data)

# What does Greenhouse Scraper do?

Greenhouse Scraper allows you to extract job data from Greenhouse's job listings:
job title, content of the job description, company name, location, salary ranges, department.

## Why scrape Greenhouse

You might want to scrape Job postings in order to:

- Monitor hiring trends for skills and technology gaps
- Create a custom database for available positions
- Automate the job search to speed up and simplify the process
- Salary benchmarking
- Competition tracking

## How to use this Greenhouse scraper?

- Create a free Apify account using your email.
- Open Greenhouse Scraper.
- (Optional) Add the list of companies that you want to scrape.
If you don't provide the list of companies, the scraper comes with the default list of dozens of companies that use Greenhouse
- (Optional) Add yout OpenAI API Key. It will be used to extract the salary ranges from the job descriptions
- (Optional) Specify the max number of jobs you want to parse per one company. Default is 10.
- (Optional) Specify the job titles you want to scrape. The scraper will do a regex matching on the string provided.
- Click "Start" and wait for the data to be extracted.
- Download your data in JSON, XML, CSV, Excel, or HTML.

## Input schema

The input for Indeed Scraper should be a job position, location and number of results. For a fuller explanation of input in JSON, head over to the input tab.

```
{
    "companies": [
        "affirm",
        "okta"
    ],
    "position_titles": [
        "engineer"
    ],
    "max_jobs": 1,
    "openai_api_key": "<your api key>"
}
```

## Output Example

The results will be wrapped into a dataset which you can find in the Storage tab.
This is a screenshot of the view that you can expect to see
![Greenhouse parser output schema](https://images.apifyusercontent.com/OVwrCQKM4zW6e6t0pe3iq_djtCGPfs3zzkE-sbSfzgU/w:1800/cb:1/L2Fzc2V0cy9vdXRwdXQucG5n.webp)

## Is it legal to scrape Indeed data?

Our scrapers are ethical and do not extract any private user data.
They only extract what the user has chosen to share publicly, on the website.
However, you should be aware that your results could contain personal data.
You should not scrape personal data unless you have a legitimate reason to do so.

If you're unsure whether your reason is legitimate, consult your lawyers.
You should not scrape personal data unless you have a legitimate reason to do so.
If you’re unsure whether your reason is legitimate, consult your lawyers.
You can also read our blog post on the legality of web scraping and ethical scraping.