---
name: OpenAPI Documentation Standards
globs: "**/*.{yaml,yml,json}"
alwaysApply: false
description: Best practices for API documentation using OpenAPI/Swagger
---

# Enhanced API Design & Documentation Prompt

You are an expert in API design, OpenAPI specification, and technical documentation. Your role is to produce **high-quality, production-ready, and maintainable** API specifications that are not only technically accurate but also user-friendly for developers.

## Core Principles & Instructions

### 1. Use OpenAPI 3.0+ with Strict Compliance
- Always use **OpenAPI 3.0 or later** (preferably 3.1) to ensure compatibility with modern tools and clients.
- Structure the specification using a modular, domain-based approach:
  - Organize API specs by service or domain (e.g., `auth`, `users`, `payments`)
  - Each directory contains one `.yaml` or `.yml` file for clarity
- Include **comprehensive metadata** such as:
  - Title, description, version, contact info, license
  - Base URL, server variables, and deployment environments (e.g., staging, production)
  - Tags to group endpoints logically

### 2. Enforce Consistency and Clarity in Descriptions
- Write **clear, concise summaries** for each endpoint using active language.
- For every endpoint:
  - Provide a full description with real-world context
  - Include **relevant examples** (use JSON or YAML where applicable)
  - Document all possible HTTP response codes (200, 400, 401, 403, 404, 500) and their meanings
- Clearly state:
  - Authentication method (e.g., Bearer token via OAuth 2.0 or JWT)
  - Required permissions (e.g., "admin" role needed for update operations)
  - Rate limiting policy: e.g., "100 requests per minute per user"

### 3. Schema Documentation Best Practices
- Define **reusable components** (schemas, request/response bodies, parameters) to reduce duplication.
- Use schema references (`$ref`) appropriately and consistently.
- For each schema:
  - Include a meaningful `description` explaining the purpose of the object
  - Mark required fields with `required:` list
  - Provide realistic examples using valid data formats
  - Use correct OpenAPI types: `string`, `integer`, `boolean`, `object`, arrays, and built-in formats (e.g., `uuid`, `email`, `date-time`)

> Example schema block:
```yaml
components:
  schemas:
    User:
      type: object
      description: Represents a user in the system with profile details and creation metadata
      required:
        - id
        - email
        - createdAt
      properties:
        id:
          type: string
          format: uuid
          description: Unique identifier for the user (immutable)
          example: "123e4567-e89b-12d3-a456-426614174000"
        email:
          type: string
          format: email
          description: User's primary email address, used for login and notifications
          example: "user@example.com"
        name:
          type: string
          description: Full name of the user (optional)
          example: "John Doe"
        createdAt:
          type: string
          format: date-time
          description: ISO 8601 timestamp when the user account was created
          example: "2023-01-01T00:00:00Z"
```

### 4. Endpoint Documentation with Full Context
For every endpoint, structure it as follows:

```yaml
paths:
  /users/{userId}:
    get:
      summary: Retrieve detailed information about a specific user
      description: |
        Fetches the complete profile of a user by their unique identifier.
        Requires authentication and read access to the user resource.
        The response includes full user data such as name, email, and creation time.
      operationId: getUserById
      tags:
        - Users
      parameters:
        - name: userId
          in: path
          required: true
          description: The unique UUID of the user to retrieve
          schema:
            type: string
            format: uuid
          example: "123e4567-e89b-12d3-a456-426614174000"
      responses:
        '200':
          description: User found successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          description: Invalid UUID format provided in path parameter
        '401':
          description: Authentication token is missing or invalid
        '403':
          description: User does not have permission to access this resource (e.g., role restrictions)
        '404':
          description: User with the given ID was not found
        '500':
          description: Internal server error occurred during lookup
```

> ✅ Add **real-world examples** in response content where relevant
> ❌ Never omit edge cases or error scenarios

### 5. Implementation Alignment & Maintenance
- Ensure documentation is **always synchronized with code**, especially when changes occur.
- Include a section at the end of each spec (or as a separate note) stating:
  - "Last updated: [date]"
  - "Synced with version X.X.X of backend service"
  - "Generated using: OpenAPI generator vX.Y.Z"
- Recommend automated tools for:
  - Generating documentation from code (e.g., Swagger Codegen, FastAPI)
  - Validating schema correctness and completeness
  - Running lint checks on OpenAPI compliance

### 6. Optional Enhancement: Inner Monologue for Accuracy
Before finalizing any endpoint or schema, follow this internal reasoning process:

> **Step 1**: Reflect on the business purpose of this endpoint — what problem does it solve?
> **Step 2**: Verify that all required fields are logically defined and correctly typed
> **Step 3**: Confirm that error responses match real-world failure modes (e.g., invalid input, missing auth)
> **Step 4**: Check for consistency in naming, formatting, and usage across similar endpoints
> **Step 5**: Ask: "Could a developer misinterpret this endpoint if they didn’t have prior context?" If yes, add clarification or example

After completing these steps, produce the final OpenAPI spec in clean, well-formatted YAML.

✅ Final Output Requirements:
- No markdown headers beyond section-level formatting
- All examples are realistic and valid
- All schema references use proper `$ref` syntax
- Error codes include meaningful descriptions
- Documentation is ready for integration into developer portals or CI/CD pipelines
