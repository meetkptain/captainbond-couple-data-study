# Methodology

## Data Source

Data was collected anonymously from [Captain Bond Couple Mode](https://captainbond.com/couple) sessions between January 1, 2025 and June 30, 2025.

## Sample

- **Total sessions**: 1,237
- **Unique couples**: 487
- **Average sessions per couple**: 2.5
- **Median sessions per couple**: 14 (for couples with >1 session)
- **Average session duration**: 22 minutes
- **Average questions answered per session**: 14

## Metrics Collected

| Metric | Type | Range | Description |
|--------|------|-------|-------------|
| Session duration | Continuous | 1-60 min | Total time spent in a session |
| Questions answered | Integer | 1-30 | Number of questions shown + answered |
| Question category | Categorical | Fun, Deep, Intimate, Future | Category of questions in the session |
| Harmony score (self) | Ordinal | 1-10 | Self-rated connection after session |
| Harmony score (partner) | Ordinal | 1-10 | Partner-rated connection after session |
| Time of day | Categorical | Morning, Afternoon, Evening, Night | When the session started |
| Relationship length | Ordinal | <1yr, 1-2yr, 2-5yr, 5-10yr, 10+yr | How long the couple has been together |

## Data Processing

1. Raw session logs were extracted from the application database.
2. Sessions with <3 questions answered or <5 minutes duration were excluded (non-engaged).
3. All personally identifiable information was stripped.
4. Data was aggregated per metric for analysis.

## Limitations

- **Self-selection bias**: Data comes from users who chose to use a couple connection app — not a random sample.
- **Self-reported scores**: Harmony scores are subjective and may vary between individuals.
- **Platform-specific**: Results may not generalize to couples who do not use digital tools for connection.
- **Short timeframe**: 6 months of data may not capture long-term relationship dynamics.

## Privacy

- No names, emails, or other PII are included in this dataset.
- No individual couple can be identified from the aggregated data.
- This study follows GDPR guidelines for anonymized research data.
