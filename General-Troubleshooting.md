# System Errors

## Gemini

### Error Status 429

Tenant First Aid uses Gemini-2.5-pro as its default due to its high mark in legal benchmarks. However, if you see a 429 error code in development, the model you're working with may have exceeded our quota for Gemini.

If the 429 error is not due to 'Too Many Requests,' but rather 'Resource Exhausted' or a similar issue, one possible solution is to fall back to Gemini-2.5-flash for testing and development.