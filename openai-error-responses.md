# OpenAI API Error Responses

OpenAI API may return several error responses in case of issues while processing a request. Here are some of the common error response payloads along with their examples:

## 1. Invalid API Key
**Description:** This error occurs when the provided API key is invalid or incorrect.

**Response Payload:**
```json
{
  "error": {
    "message": "Invalid API key provided.",
    "type": "invalid_request_error",
    "code": "invalid_api_key"
  }
}
```

## 2. Rate Limit Exceeded
**Description:** This error occurs when the user exceeds their quota or rate limit.

**Response Payload:**
```json
{
  "error": {
    "message": "You are sending requests too quickly. Please try again later.",
    "type": "rate_limit_error",
    "code": "rate_limit_exceeded"
  }
}
```

## 3. Resource Not Found
**Description:** This error indicates that the requested resource does not exist.

**Response Payload:**
```json
{
  "error": {
    "message": "Resource not found.",
    "type": "invalid_request_error",
    "code": "resource_not_found"
  }
}
```

## 4. Request Timeout
**Description:** This error indicates that the request took too long to process, resulting in a timeout.

**Response Payload:**
```json
{
  "error": {
    "message": "The request timed out.",
    "type": "api_error",
    "code": "request_timeout"
  }
}
```

## 5. Insufficient Funds
**Description:** This error occurs when the user's balance is insufficient to complete the request.

**Response Payload:**
```json
{
  "error": {
    "message": "Insufficient funds to complete the request.",
    "type": "payment_error",
    "code": "insufficient_funds"
  }
}
```

## Additional Information
These errors help developers identify what went wrong with their API requests, making it easier to debug and fix issues with their applications. Always refer to the official documentation for more detailed information about error codes and their meanings.