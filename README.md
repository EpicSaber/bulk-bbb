[Bulk Bbb](https://apify.com/canadesk/bulk-bbb?fpr=data)

🌎 Works for both BBB United States and Canada! Supports Reviews and Complaints.

## Collect Company Reviews

Expected URL format: [https://www.bbb.org/{...}/customer-reviews](https://www.bbb.org/%7B...%7D/customer-reviews)

## Collect Company Complaints

Expected URL format: [https://www.bbb.org/{...}/complaints](https://www.bbb.org/%7B...%7D/complaints)

## Response Format

⚠ Make sure to adjust Input parameter "Filter - Days"!

```
[
    {
        "category": string,
        "user": string,     // Reviews only
        "status": string,   // Complaints only
        "type": string,     // Complaints only
        "stars": integer,   // Reviews only
        "date": string,
        "source_url": string,
        "details": string,
        "responses": object // Complaints only
    },
    ...
]
```

## Support

Open an issue with your Input and Run URL.

Always use a proxy!