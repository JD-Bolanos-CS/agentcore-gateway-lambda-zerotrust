# Lab 2: AgentCore Gateway Lambda Targets with Zero-Trust

**AI Dojo - Blue Belt (Weeks 6-7)**
**Repository**: `agentcore-gateway-lambda-zerotrust`
**Duration**: 3-4 days
**Stories**: 5

## Overview

Learn to configure AWS Lambda functions as AgentCore Gateway targets with zero-trust security. The gateway's OAuth authorizer validates JWTs, and IAM policies enforce least-privilege access. Circuit breaker patterns use Lambda reserved concurrency, and cached fallbacks provide resilience.

## Learning Objectives

- Configure Cognito OAuth authorizer on AgentCore Gateway
- Add Lambda functions as gateway targets with scoped IAM policies
- Validate least-privilege policies with IAM Policy Simulator
- Implement resilience with Lambda concurrency limits and caching
- Understand gateway's JWT validation vs. custom implementation

## Lab Architecture

```
Agent Request with JWT (Cognito scope: tools:cost_calculator)
  ↓
AgentCore Gateway OAuth Authorizer validates JWT
  ↓
Gateway invokes Lambda with IAM authorization
  ↓
Lambda executes with scoped IAM policy (least-privilege)
  │  ├─ Cost Calculator → read-only DynamoDB:GetItem
  │  ├─ Invoice Generator → write-only DynamoDB:PutItem
  │  └─ Schedule Optimizer → query DynamoDB (no PII access)
  ↓
Lambda Response
  ↓
Redis Cache Layer (custom) → fallback if Lambda fails
  ↓
Gateway returns result via MCP
```

## What AgentCore Gateway Provides

- ✅ JWT signature validation using Cognito (automatic)
- ✅ Lambda invocation via IAM (direct)
- ✅ Scope-based authorization
- ✅ CloudWatch logging of Lambda calls

## What You Must Build (Custom Implementation)

- ⚠️ IAM least-privilege policies for each Lambda
- ⚠️ Redis caching layer for fallback responses
- ⚠️ Circuit breaker logic using Lambda concurrency limits
- ⚠️ IAM Policy Simulator validation tests

## Prerequisites

- Completed Lab 1 (AgentCore Gateway Multi-Target)
- AWS Account with Lambda, DynamoDB, ElastiCache permissions
- Python 3.9+
- Understanding of IAM policies and JWT

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure OAuth Authorizer

```bash
python configure_oauth_authorizer.py
```

### 3. Deploy Lambda Functions

```bash
python deploy_lambdas.py
```

### 4. Add Lambda Targets to Gateway

```bash
python add_lambda_targets.py
```

### 5. Test Zero-Trust Security

```bash
python test_zero_trust.py
```

## Repository Structure

```
agentcore-gateway-lambda-zerotrust/
├── README.md                          # This file
├── DOJO_MAPPING.md                    # Comprehensive lab documentation
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
├── LICENSE                            # MIT License
├── configure_oauth_authorizer.py      # Story 2.1: Cognito OAuth
├── deploy_lambdas.py                  # Deploy 3 Lambda functions
├── add_lambda_targets.py              # Story 2.2 & 2.3: Add targets
├── configure_cache_layer.py           # Story 2.4: Redis caching
├── test_zero_trust.py                 # Story 2.5: Security tests
├── lambdas/                           # Lambda function code
│   ├── cost_calculator/
│   │   ├── lambda_function.py
│   │   ├── requirements.txt
│   │   └── iam_policy.json
│   ├── invoice_generator/
│   │   ├── lambda_function.py
│   │   ├── requirements.txt
│   │   └── iam_policy.json
│   └── schedule_optimizer/
│       ├── lambda_function.py
│       ├── requirements.txt
│       └── iam_policy.json
├── tests/                             # Test suite
│   ├── test_oauth.py
│   ├── test_lambda_targets.py
│   ├── test_iam_policies.py
│   ├── test_cache_layer.py
│   └── test_pass_criteria.py
├── docs/                              # Additional documentation
│   ├── iam_policy_guide.md
│   ├── jwt_scopes.md
│   └── troubleshooting.md
└── examples/                          # Example code
    ├── invoke_with_jwt.py
    └── test_policy_simulator.py
```

## User Stories (5 Total)

### Story 2.1: Configure Gateway with Cognito OAuth Authorizer
Configure gateway to use Cognito for JWT validation with scoped access.

### Story 2.2: Add Cost Calculator Lambda as Gateway Target
Create Lambda with read-only DynamoDB access, validate with Policy Simulator.

### Story 2.3: Add Invoice Generator and Schedule Optimizer Lambda Targets
Create 2 additional Lambdas with scoped IAM policies, all validated.

### Story 2.4: Implement Gateway Error Handling and Cached Fallbacks
Configure Lambda reserved concurrency and Redis cache for resilience.

### Story 2.5: Validate Zero-Trust Security with Automated Tests
Run comprehensive security tests including IAM Policy Simulator.

## Pass Criteria

**Correctness**:
- All 3 Lambdas callable via gateway with valid JWT
- Invalid JWT → 401 Unauthorized
- Valid JWT with wrong scope → 403 Forbidden
- Expired JWT → 401, refresh token flow works

**Security** (IAM Policy Simulator):
- Cost Calculator CAN read `materials_pricing`
- Cost Calculator CANNOT write `materials_pricing`
- Cost Calculator CANNOT read `customer_data`
- Invoice Generator CAN write `invoices`
- Invoice Generator CANNOT delete `invoices`
- Schedule Optimizer CAN query `crew_availability`
- Schedule Optimizer CANNOT access `payroll`

**Resilience**:
- Lambda concurrency limit → fast failure
- Cached fallback works when Lambda unavailable
- Cache hit rate ≥40% after 100 invocations
- P95 latency <3s end-to-end

## Lambda Functions

### 1. Cost Calculator
- **Purpose**: Calculate project costs from materials and labor
- **DynamoDB Access**: Read-only `materials_pricing` table
- **IAM Policy**: `dynamodb:GetItem` only, explicit deny on writes
- **Input**: `{project_size_sqft, materials_list, labor_hours}`
- **Output**: `{itemized_cost, total_cost, margin}`

### 2. Invoice Generator
- **Purpose**: Create invoices for completed projects
- **DynamoDB Access**: Write-only `invoices` table
- **IAM Policy**: `dynamodb:PutItem` only, explicit deny on deletes
- **Input**: `{project_id, line_items, customer_id, due_date}`
- **Output**: `{invoice_id, invoice_pdf_url, total_amount}`

### 3. Schedule Optimizer
- **Purpose**: Optimize crew and equipment scheduling
- **DynamoDB Access**: Query `crew_availability`, `equipment_availability`
- **IAM Policy**: `dynamodb:Query` only, explicit deny on PII tables
- **Input**: `{project_list, date_range, constraints}`
- **Output**: `{optimized_schedule, crew_assignments, equipment_allocations}`

## Troubleshooting

### JWT validation fails
- Verify Cognito user pool ARN in gateway config
- Check JWT token format and scopes
- Ensure token not expired

### Lambda invocation fails
- Check IAM role has `lambda:InvokeFunction`
- Verify Lambda function ARN is correct
- Review Lambda execution logs in CloudWatch

### Policy Simulator shows unexpected results
- Ensure correct IAM role ARN being tested
- Check for conflicting policies (SCP, permission boundaries)
- Verify resource ARNs match exactly

### Cache not working
- Verify ElastiCache/Redis endpoint accessible
- Check security group allows inbound connections
- Test Redis connectivity: `redis-cli ping`

## Resources

- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [IAM Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- [Cognito OAuth 2.0](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-idp-settings.html)
- [Blue Belt User Stories](../BLUE_BELT_USER_STORIES.md)

## License

MIT License - SuperiorCS Group

---

**AI Dojo Blue Belt - Lab 2**
**Version**: 1.0
**Last Updated**: December 2, 2025
