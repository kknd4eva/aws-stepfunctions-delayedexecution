# Delayed Execution POC

This POC demonstrates using AWS Step Functions Wait State for delayed execution based on datetime values stored in DynamoDB.

## Testing

```bash
# Get the API endpoint from stack outputs
API_ENDPOINT=$(aws cloudformation describe-stacks --stack-name delayed-execution-poc --query 'Stacks[0].Outputs[?OutputKey==`ApiEndpoint`].OutputValue' --output text)

# Send a test promotion (adjust startDateTime to a few minutes in the future)
curl -X POST $API_ENDPOINT \
  -H 'Content-Type: application/json' \
  -d '{
    "promotionName": "Test Promotion",
    "description": "Test promotion for delayed execution",
    "startDateTime": "2025-09-03T01:50:00.000Z"
  }'
```

## Monitoring

- Check Step Functions executions in AWS Console
- View CloudWatch logs in `/aws/stepfunctions/delayed-execution-poc-delayed-execution`
- Monitor DynamoDB table: `delayed-execution-poc-promotions`

The Step Functions execution will wait until the specified `startDateTime` before logging "activated" to CloudWatch.
