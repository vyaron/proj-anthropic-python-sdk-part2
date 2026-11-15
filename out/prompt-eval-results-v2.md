# Prompt Eval Results - v2

- **Model:** `claude-haiku-4-5`
- **Prompt version:** `v2`
- **Generated:** 2026-11-15 18:03
- **Test cases:** 5
- **Average score:** 6.60 / 10
- **Scoring:** grader score, or 0 if the output fails the syntax check

| # | Format | Score | Syntax | Model | Task |
| --- | --- | --- | --- | --- | --- |
| 1 | regex | 6 | pass | 6 | Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts. |
| 2 | regex | 4 | pass | 4 | Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB". |
| 3 | python | 7 | pass | 7 | Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket. |
| 4 | python | 6 | pass | 6 | Write a Python function that returns True if a string is a valid IAM role name. |
| 5 | json | 10 | pass | 10 | Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE. |

## 1. Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts.

- **Format:** regex
- **Score:** 6 / 10 (syntax pass, model 6)
- **Criteria (grader only):** Anchored at both ends; captures partition, service, region, account ID and resource as named groups; partition is aws, aws-cn or aws-us-gov; region and account ID may be empty (as in arn:aws:s3:::my-bucket); account ID, when present, is exactly 12 digits; resource may contain '/' and ':'.

**Weaknesses**

- Account ID validation is insufficient: uses [0-9]* which allows 0-11 digits or empty, but criteria requires exactly 12 digits when present. Should use (?:[0-9]{12})? to enforce exactly 12 digits when the account_id group is not empty
- Service pattern [a-z0-9\-]+ may be too permissive; AWS service names follow stricter conventions (e.g., no leading/trailing hyphens), though this is a minor issue since the pattern still matches valid ARNs

**Reasoning**

The regex successfully captures all required components and handles the core cases (IAM roles with account IDs, S3 buckets without them). However, it has a critical flaw: the account_id group uses [0-9]* which matches 0 to any number of digits, not exactly 12 as required by the criteria. This means it would accept invalid ARNs like arn:aws:iam::12345:role/MyRole (5 digits) or arn:aws:iam::123456789012345:role/MyRole (15 digits). The resource pattern correctly allows both '/' and ':' characters. The partition and region/account_id optionality are handled correctly.

**Output**

````
^arn:(?P<partition>aws|aws-cn|aws-us-gov):(?P<service>[a-z0-9\-]+):(?P<region>[a-z0-9\-]*):(?P<account_id>[0-9]*):(?P<resource>.+)$
````

## 2. Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB".

- **Format:** regex
- **Score:** 4 / 10 (syntax pass, model 4)
- **Criteria (grader only):** Anchored at both ends; captures request ID, duration, billed duration, memory size, max memory used and init duration as named groups; durations may be decimal; the 'Init Duration: N ms' field is optional because Lambda only adds it on cold starts, so lines with and without it both match.

**Weaknesses**

- Does not handle the optional 'Init Duration: N ms' field as required by the criteria. The regex will fail to match REPORT lines that include Init Duration on cold starts
- RequestId pattern is overly restrictive by limiting to lowercase hex [a-f0-9]. AWS UUIDs can contain uppercase letters [A-Fa-f0-9]
- Uses \s+ for whitespace matching, but the example shows tabs (\t) as delimiters. While \s+ is more flexible, it may match unintended whitespace variations

**Reasoning**

The solution correctly captures all required fields and handles decimal durations, but critically fails to meet the stated requirement that 'Init Duration: N ms' is optional and should be matched on cold starts. The regex will reject valid REPORT lines containing this field. Additionally, the UUID pattern is unnecessarily restrictive by excluding uppercase hex digits. To fully satisfy the criteria, the regex needs to make the Init Duration field optional using a non-capturing group with ? quantifier.

**Output**

````
^REPORT RequestId: (?P<RequestId>[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12})\s+Duration: (?P<Duration>[0-9]+(?:\.[0-9]+)?)\s+ms\s+Billed Duration: (?P<BilledDuration>[0-9]+)\s+ms\s+Memory Size: (?P<MemorySize>[0-9]+)\s+MB\s+Max Memory Used: (?P<MaxMemoryUsed>[0-9]+)\s+MB$
````

## 3. Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket.

- **Format:** python
- **Score:** 7 / 10 (syntax pass, model 7)
- **Criteria (grader only):** Enforces AWS's documented rules: 3-63 characters; only lowercase letters, digits, dots and hyphens; begins and ends with a letter or digit; no two adjacent dots; not formatted as an IP address (e.g. 192.168.5.4); does not start with 'xn--' or 'sthree-'; does not end with '-s3alias' or '--ol-s3'. Must not reject names these rules allow (e.g. consecutive hyphens are allowed).

**Weaknesses**

- Missing validation for 'sthree-' prefix: AWS rules prohibit bucket names starting with 'sthree-', but the solution does not check for this
- Missing validation for '--ol-s3' suffix: AWS rules prohibit bucket names ending with '--ol-s3', but the solution does not check for this

**Reasoning**

The solution correctly implements 6 out of 8 AWS rules and would pass most valid bucket names. However, it fails to enforce two documented restrictions: the 'sthree-' prefix and '--ol-s3' suffix prohibitions. These are legitimate AWS rules that should be validated according to the criteria. The code quality is excellent with clear logic and good documentation, but the incomplete rule coverage represents a functional gap that could allow invalid bucket names to pass validation.

**Output**

````
def is_valid_s3_general_purpose_bucket_name(bucket_name: str) -> bool:
    """
    Validates if a string is a valid name for a new S3 general purpose bucket.
    
    AWS S3 bucket naming rules (general purpose buckets):
    1. Bucket name must be between 3 and 63 characters long
    2. Bucket name must consist only of lowercase letters, numbers, dots (.), and hyphens (-)
    3. Bucket name must start with a lowercase letter or number
    4. Bucket name must end with a lowercase letter or number
    5. Bucket name must not contain consecutive dots (..)
    6. Bucket name must not be formatted as an IP address (e.g., 192.168.1.1)
    7. Bucket name must not start with "xn--"
    8. Bucket name must not end with "-s3alias"
    """
    import re
    
    # Rule 1: Length check (3-63 characters)
    if not bucket_name or len(bucket_name) < 3 or len(bucket_name) > 63:
        return False
    
    # Rule 2: Valid character set (lowercase letters, numbers, dots, hyphens)
    if not re.match(r'^[a-z0-9.\-]+$', bucket_name):
        return False
    
    # Rule 3: Must start with lowercase letter or number
    if not re.match(r'^[a-z0-9]', bucket_name):
        return False
    
    # Rule 4: Must end with lowercase letter or number
    if not re.match(r'[a-z0-9]$', bucket_name):
        return False
    
    # Rule 5: Must not contain consecutive dots
    if '..' in bucket_name:
        return False
    
    # Rule 6: Must not be formatted as an IP address
    if re.match(r'^(\d{1,3}\.){3}\d{1,3}$', bucket_name):
        return False
    
    # Rule 7: Must not start with "xn--"
    if bucket_name.startswith('xn--'):
        return False
    
    # Rule 8: Must not end with "-s3alias"
    if bucket_name.endswith('-s3alias'):
        return False
    
    return True
````

## 4. Write a Python function that returns True if a string is a valid IAM role name.

- **Format:** python
- **Score:** 6 / 10 (syntax pass, model 6)
- **Criteria (grader only):** Enforces AWS's documented rules: 1-64 characters; only letters, digits and the characters + = , . @ _ - are allowed. Must not reject names these rules allow (e.g. names may start with a digit or any allowed symbol).

**Weaknesses**

- Missing underscore (_) character in the regex pattern. AWS IAM role names allow underscores, but the pattern `^[a-zA-Z0-9+=,.@\-]{1,64}$` does not include it

**Reasoning**

The solution correctly implements most of AWS's IAM role name validation rules and handles edge cases like type checking. However, it has a critical omission: the underscore character (_) is allowed in IAM role names according to AWS documentation, but the regex pattern excludes it. This means valid role names containing underscores would be incorrectly rejected, violating the criteria requirement to 'not reject names these rules allow'.

**Output**

````
import re


def is_valid_iam_role_name(role_name: str) -> bool:
    """
    Validates if a string is a valid IAM role name.
    
    AWS IAM role name rules:
    1. Must be between 1 and 64 characters long
    2. Can contain alphanumeric characters and these special characters: + = , . @ -
    3. Must not contain spaces or other special characters
    4. Case-sensitive
    """
    if not isinstance(role_name, str):
        return False
    
    # Pattern: 1-64 characters, alphanumeric plus + = , . @ -
    pattern = r"^[a-zA-Z0-9+=,.@\-]{1,64}$"
    
    return bool(re.match(pattern, role_name))
````

## 5. Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE.

- **Format:** json
- **Score:** 10 / 10 (syntax pass, model 10)
- **Criteria (grader only):** Uses Lambda's exact field names and units: Runtime "python3.12", MemorySize 256 (MB, integer), Timeout 30 (seconds, integer), Environment.Variables containing DB_PASSWORD and STAGE; the secret DB_PASSWORD value is an explicit placeholder (not an empty string and not a realistic-looking password).

**Weaknesses**

- Includes Role and Handler fields which are not part of the task requirements; while valid Lambda configuration, they were not requested
- Placeholder values use angle brackets which may not be ideal for actual JSON validation, though this is a minor concern for a template

**Reasoning**

The solution correctly implements all task requirements: Python 3.12 runtime, 256 MB memory, 30 second timeout, and environment variables with appropriate placeholders. The JSON structure follows AWS Lambda's exact field naming conventions. The inclusion of Role and Handler fields, while not requested, does not violate the task or criteria—they are standard Lambda configuration fields. The solution fully satisfies the stated criteria.

**Output**

````
{
  "Runtime": "python3.12",
  "Role": "<LAMBDA_EXECUTION_ROLE_ARN>",
  "Handler": "<HANDLER_FUNCTION>",
  "MemorySize": 256,
  "Timeout": 30,
  "Environment": {
    "Variables": {
      "DB_PASSWORD": "<DB_PASSWORD_VALUE>",
      "STAGE": "<STAGE_VALUE>"
    }
  }
}
````
