# Kafi_RSA - AI-Powered Crypto Marketing Automation

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Active%20Development-yellow.svg)

## Overview

Kafi_RSA is an intelligent, compliance-aware automation system for crypto marketing and referral tracking. It leverages Google Gemini AI to generate educational content, applies machine learning for engagement prediction, and manages referral campaigns ethically across social platforms.

### Key Features

✨ **AI-Powered Content Generation**
- Gemini 2.5 Flash integration for dynamic content creation
- Educational content focused on value, not spam
- Multi-format output (Reddit posts, Twitter threads, educational guides)

🧠 **Machine Learning Enhancements**
- Sentiment analysis on generated content
- Engagement prediction before posting
- Compliance filtering to avoid policy violations
- A/B testing framework for post performance

📊 **Analytics & Tracking**
- Referral click tracking with unique URLs
- Conversion funnel analytics
- Community engagement scoring
- Performance dashboards and reports

🔐 **Security & Compliance**
- Environment-based configuration management
- Encrypted credential storage
- Audit logs for all actions
- Reddit/Twitter policy compliance checks
- Manual review workflow before posting

🤖 **Social Platform Integration**
- Reddit API for targeted community posting
- Twitter/X API ready
- Facebook/Meta support planned
- Community rule compliance validation

## Project Structure

```
Kafi_RSA/
├── src/
│   ├── __init__.py
│   ├── main.py                 # Entry point
│   ├── config.py               # Configuration management
│   ├── logger.py               # Logging setup
│   ├── ai/
│   │   ├── __init__.py
│   │   ├── gemini_client.py    # Gemini AI integration
│   │   ├── content_generator.py # Content generation logic
│   │   └── prompt_templates.py # AI prompt templates
│   ├── ml/
│   │   ├── __init__.py
│   │   ├── sentiment_analyzer.py # Sentiment analysis
│   │   ├── engagement_predictor.py # Engagement prediction
│   │   ├── compliance_checker.py # Policy compliance
│   │   └── models.py           # ML model utilities
│   ├── social/
│   │   ├── __init__.py
│   │   ├── reddit_client.py    # Reddit API wrapper
│   │   ├── twitter_client.py   # Twitter API wrapper
│   │   ├── post_manager.py     # Post scheduling & management
│   │   └── community_rules.py  # Community rule validation
│   ├── database/
│   │   ├── __init__.py
│   │   ├── db_manager.py       # Database operations
│   │   ├── models.py           # SQLite ORM models
│   │   └── migrations.py       # Database schema migrations
│   ├── analytics/
│   │   ├── __init__.py
│   │   ├── tracker.py          # Referral tracking
│   │   ├── metrics.py          # Performance metrics
│   │   └── reports.py          # Analytics reports
│   ├── api/
│   │   ├── __init__.py
│   │   ├── app.py              # Flask API
│   │   └── routes.py           # API endpoints
│   └── utils/
│       ├── __init__.py
│       ├── validators.py       # Input validation
│       ├── decorators.py       # Utility decorators
│       └── helpers.py          # Helper functions
├── tests/
│   ├── __init__.py
│   ├── test_content_generator.py
│   ├── test_sentiment_analyzer.py
│   ├── test_compliance_checker.py
│   ├── test_reddit_client.py
│   └── test_database.py
├── data/
│   ├── .gitkeep
│   └── backups/                # Database backups
├── logs/
│   └── .gitkeep
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI pipeline
│       ├── content-generation.yml # Scheduled content gen
│       └── analytics.yml       # Analytics reports
├── docs/
│   ├── SETUP.md                # Setup guide
│   ├── API.md                  # API documentation
│   ├── ML_MODELS.md            # ML model documentation
│   └── COMPLIANCE.md           # Compliance guidelines
├── .env.example                # Environment template
├── .gitignore
├── requirements.txt
├── setup.py
├── Dockerfile
├── docker-compose.yml
├── pytest.ini
├── pyproject.toml
└── README.md
```

## Quick Start

### Prerequisites

- Python 3.9+
- Git
- Reddit API credentials
- Google Gemini API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/tshepokadiaka5/Kafi_RSA.git
   cd Kafi_RSA
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys and credentials
   nano .env
   ```

5. **Initialize database**
   ```bash
   python src/database/migrations.py
   ```

6. **Run the application**
   ```bash
   python src/main.py
   ```

## Usage

### Generate Educational Content

```python
from src.ai.content_generator import ContentGenerator

generator = ContentGenerator()
content = generator.generate(
    topic="BTCC Trading Platform",
    content_type="educational_post",
    platform="reddit"
)

print(content)
```

### Analyze Sentiment & Engagement

```python
from src.ml.sentiment_analyzer import SentimentAnalyzer
from src.ml.engagement_predictor import EngagementPredictor

analyzer = SentimentAnalyzer()
predictor = EngagementPredictor()

sentiment = analyzer.analyze(content)
engagement_score = predictor.predict(content, platform="reddit")

if sentiment['score'] > 0.6 and engagement_score > 0.5:
    print("✅ Content approved for posting")
else:
    print("❌ Content needs revision")
```

### Post to Reddit

```python
from src.social.reddit_client import RedditClient

reddit = RedditClient()
subreddit = "cryptocurrency"  # Example community

# Check community rules first
if reddit.validate_community_rules(subreddit, content):
    post = reddit.post(subreddit, title, content)
    print(f"Posted: {post.url}")
```

### Track Referrals

```python
from src.analytics.tracker import ReferralTracker

tracker = ReferralTracker()
click = tracker.record_click(
    referral_code="Uflbsun",
    platform="reddit",
    community="cryptocurrency"
)

stats = tracker.get_statistics()
print(f"Total clicks: {stats['total_clicks']}")
print(f"Conversion rate: {stats['conversion_rate']}%")
```

## Machine Learning Features

### Sentiment Analysis
- Evaluates emotional tone of generated content
- Filters out overly promotional or negative content
- Minimum score threshold: 0.6/1.0

### Engagement Prediction
- Predicts post engagement before publishing
- Platform-specific models (Reddit, Twitter, etc.)
- Minimum score threshold: 0.5/1.0

### Compliance Checker
- Validates against platform ToS
- Checks for policy violations (spam, referral links, etc.)
- Community rule validation
- Automatic flagging of risky content

## GitHub Actions Workflows

### CI/CD Pipeline (`.github/workflows/ci.yml`)
- Runs on every push and PR
- Tests, linting, and code coverage
- Database schema validation

### Content Generation (`content-generation.yml`)
- Scheduled daily content generation
- Automatic ML filtering and approval
- Post queue management

### Analytics Reports (`analytics.yml`)
- Weekly performance summaries
- Referral conversion tracking
- Engagement metrics dashboard

## API Endpoints

### Content Management
- `POST /api/content/generate` - Generate content
- `GET /api/content/pending` - View pending posts
- `POST /api/content/approve/:id` - Approve post
- `DELETE /api/content/:id` - Delete post

### Analytics
- `GET /api/analytics/referrals` - Referral stats
- `GET /api/analytics/engagement` - Engagement metrics
- `GET /api/analytics/reports` - Generate reports

### Admin
- `POST /api/admin/sync` - Force sync
- `GET /api/admin/logs` - View system logs
- `POST /api/admin/health` - System health check

## Compliance & Ethics

✅ **What This Project Does**
- Creates educational, value-driven content
- Respects community guidelines and rules
- Requires manual review before posting
- Tracks and reports all activities
- Maintains transparent audit logs

❌ **What This Project Does NOT Do**
- Spam referral links indiscriminately
- Bypass community moderation
- Violate platform terms of service
- Engage in deceptive practices
- Auto-post without review

## Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src

# Run specific test file
pytest tests/test_content_generator.py -v
```

## Docker Deployment

```bash
# Build image
docker build -t kafi-rsa:latest .

# Run container
docker run -d \
  --name kafi-rsa \
  -e GEMINI_API_KEY=your_key \
  -e REDDIT_CLIENT_ID=your_id \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  -p 5000:5000 \
  kafi-rsa:latest
```

## Monitoring & Logging

- All actions logged to `logs/` directory
- Log levels: DEBUG, INFO, WARNING, ERROR
- Prometheus metrics endpoint: `http://localhost:5000/metrics`
- Audit trail for compliance verification

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Support

- 📚 [Documentation](./docs/)
- 🐛 [Report Issues](https://github.com/tshepokadiaka5/Kafi_RSA/issues)
- 💬 [Discussions](https://github.com/tshepokadiaka5/Kafi_RSA/discussions)

## Contact

- **Development & Maintenance**: tshepokadiaka5@gmail.com
- **Public Inquiries**: realpipmarket@gmail.com

## Disclaimer

This project is for educational and legitimate marketing purposes. Users are responsible for:
- Complying with all platform terms of service
- Following local and international regulations
- Ensuring all content is truthful and compliant
- Respecting community guidelines

The creators are not liable for misuse of this software.
