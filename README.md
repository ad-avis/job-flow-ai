# JobFlow.ai

**AI-powered job application tracker with resume tailoring and fit scoring.**

Live app → [job-flow-app.replit.app](https://job-flow-app.replit.app)

-----

## What it does

JobFlow.ai helps job seekers move faster and apply smarter. Instead of managing applications in a spreadsheet and manually rewriting your resume for every role, JobFlow handles both — in one place.

- **Application tracking** — Log and manage every job you’ve applied to, with status, dates, and notes
- **Resume upload & parsing** — Upload your resume (multi-page PDF supported) and JobFlow extracts the content for analysis
- **Fit scoring** — Paste a job description and get an instant match score showing how well your background aligns
- **AI resume tailoring** — Generate a role-specific resume version that maps your experience to what the job actually asks for

-----

## Tech stack

|Layer         |Technology            |
|--------------|----------------------|
|Frontend      |React, TypeScript     |
|AI            |Claude API (Anthropic)|
|Hosting       |Replit                |
|Resume parsing|pdf.js                |

-----

## Getting started

### Prerequisites

- Node.js 18+
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/jobflow-ai.git
cd jobflow-ai
npm install
```

### Environment variables

Create a `.env` file in the project root:

```
ANTHROPIC_API_KEY=your_api_key_here
```

### Run locally

```bash
npm run dev
```

Open <http://localhost:5173> in your browser.

-----

## Usage

1. **Upload your resume** — PDF upload parses your experience, skills, and history automatically
1. **Add a job** — Paste the job title, company, and job description
1. **Get your fit score** — See how well you match the role and where the gaps are
1. **Tailor your resume** — Generate a targeted resume version optimized for that specific JD
1. **Track your pipeline** — Update application status as you move through the process

-----

## Pricing

JobFlow.ai uses a tiered model:

|Tier|Details                                       |
|----|----------------------------------------------|
|Free|Limited applications and fit scores per month |
|Pro |Unlimited applications, tailoring, and scoring|

-----

## Roadmap

- [ ] Cover letter generation
- [ ] Interview prep by role
- [ ] Application analytics dashboard
- [ ] Chrome extension for one-click job capture

-----

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you’d like to change.

1. Fork the repo
1. Create a feature branch (`git checkout -b feature/your-feature`)
1. Commit your changes (`git commit -m 'Add your feature'`)
1. Push to the branch (`git push origin feature/your-feature`)
1. Open a pull request

-----

## License

[MIT](LICENSE)

-----

Built by [Abbie](https://github.com/YOUR_USERNAME) · Powered by [Claude](https://anthropic.com)