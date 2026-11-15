# Prompt Eval Results - v1

- **Model:** `claude-haiku-4-5`
- **Prompt version:** `v1`
- **Generated:** 2026-11-15 18:04
- **Test cases:** 5
- **Average score:** 4.80 / 10
- **Scoring:** grader score, or 0 if the output fails the syntax check

| # | Format | Score | Syntax | Model | Task |
| --- | --- | --- | --- | --- | --- |
| 1 | regex | 4 | pass | 4 | Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts. |
| 2 | regex | 5 | pass | 5 | Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB". |
| 3 | python | 4 | pass | 4 | Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket. |
| 4 | python | 4 | pass | 4 | Write a Python function that returns True if a string is a valid IAM role name. |
| 5 | json | 7 | pass | 7 | Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE. |

## 1. Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts.

- **Format:** regex
- **Score:** 4 / 10 (syntax pass, model 4)
- **Criteria (grader only):** Anchored at both ends; captures partition, service, region, account ID and resource as named groups; partition is aws, aws-cn or aws-us-gov; region and account ID may be empty (as in arn:aws:s3:::my-bucket); account ID, when present, is exactly 12 digits; resource may contain '/' and ':'.

**Weaknesses**

- Does not use named groups as required by criteria; uses unnamed capture groups instead
- Does not validate partition (aws, aws-cn, aws-us-gov); accepts any non-colon string
- Does not validate account ID format; accepts any characters instead of requiring exactly 12 digits when present

**Reasoning**

The regex has the correct overall structure and handles the basic ARN format with proper anchoring and optional empty fields. However, it fails three explicit criteria requirements: (1) named groups are not used, (2) partition validation is missing, and (3) account ID validation is absent. While the regex would match valid ARNs, it would also incorrectly match invalid ones like 'arn:aws-invalid:s3:::bucket' or 'arn:aws:iam::abc:role/MyRole'.

**Output**

````
^arn:aws:([^:]+):([^:]*):([^:]*):(.+)$
````

## 2. Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB".

- **Format:** regex
- **Score:** 5 / 10 (syntax pass, model 5)
- **Criteria (grader only):** Anchored at both ends; captures request ID, duration, billed duration, memory size, max memory used and init duration as named groups; durations may be decimal; the 'Init Duration: N ms' field is optional because Lambda only adds it on cold starts, so lines with and without it both match.

**Weaknesses**

- Missing anchors (^ and $) at the beginning and end of the regex, violating the 'anchored at both ends' requirement
- Does not handle the optional 'Init Duration: N ms' field, which should be included for cold start scenarios per the criteria

**Reasoning**

The regex successfully captures all required named groups and handles decimal durations correctly. However, it fails two explicit criteria: it lacks anchors at both ends (should start with ^ and end with $), and it completely omits support for the optional Init Duration field that appears on Lambda cold starts. The Init Duration field should be positioned after Billed Duration and made optional using a non-capturing group with ? quantifier.

**Output**

````
REPORT RequestId: (?P<request_id>[a-f0-9\-]+)\s+Duration: (?P<duration>[\d.]+) ms\s+Billed Duration: (?P<billed_duration>\d+) ms\s+Memory Size: (?P<memory_size>\d+) MB\s+Max Memory Used: (?P<max_memory_used>\d+) MB
````

## 3. Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket.

- **Format:** python
- **Score:** 4 / 10 (syntax pass, model 4)
- **Criteria (grader only):** Enforces AWS's documented rules: 3-63 characters; only lowercase letters, digits, dots and hyphens; begins and ends with a letter or digit; no two adjacent dots; not formatted as an IP address (e.g. 192.168.5.4); does not start with 'xn--' or 'sthree-'; does not end with '-s3alias' or '--ol-s3'. Must not reject names these rules allow (e.g. consecutive hyphens are allowed).

**Weaknesses**

- Incorrectly rejects bucket names with consecutive hyphens (--), which AWS allows. The criteria explicitly states 'consecutive hyphens are allowed' and this is not an AWS restriction
- Missing validation for dots: AWS rules state 'no two adjacent dots' but the solution doesn't check for '..' patterns
- Missing validation for 'sthree-' prefix, which AWS documentation states bucket names cannot start with
- Missing validation for '--ol-s3' suffix, which AWS documentation states bucket names cannot end with
- Does not validate that dots are allowed characters in bucket names (the solution only allows lowercase letters, numbers, and hyphens)

**Reasoning**

The solution implements a reasonable subset of S3 bucket naming rules but has critical gaps and one significant error. It incorrectly rejects valid bucket names containing consecutive hyphens, violating the explicit criteria. It also fails to implement four documented AWS restrictions: the 'sthree-' prefix check, '--ol-s3' suffix check, consecutive dots validation, and dot character support. These omissions mean the solution would incorrectly reject some valid bucket names and fail to catch some invalid ones.

**Output**

````
def is_valid_s3_bucket_name(name: str) -> bool:
    """
    Validates if a string is a valid name for a new S3 general purpose bucket.
    
    Rules for S3 bucket names:
    - Must be between 3 and 63 characters long
    - Can consist only of lowercase letters, numbers, and hyphens (-)
    - Must start with a lowercase letter or number
    - Must end with a lowercase letter or number
    - Cannot contain consecutive hyphens
    - Cannot be formatted as an IP address (e.g., 192.168.1.1)
    - Cannot start with "xn--"
    - Cannot end with "-s3alias"
    """
    
    # Check length
    if not name or len(name) < 3 or len(name) > 63:
        return False
    
    # Check if it matches IP address format
    if all(part.isdigit() for part in name.split('.')):
        return False
    
    # Check if starts with "xn--"
    if name.startswith("xn--"):
        return False
    
    # Check if ends with "-s3alias"
    if name.endswith("-s3alias"):
        return False
    
    # Check characters - only lowercase letters, numbers, and hyphens
    if not all(c.islower() or c.isdigit() or c == '-' for c in name):
        return False
    
    # Must start with lowercase letter or number
    if not (name[0].islower() or name[0].isdigit()):
        return False
    
    # Must end with lowercase letter or number
    if not (name[-1].islower() or name[-1].isdigit()):
        return False
    
    # Cannot contain consecutive hyphens
    if "--" in name:
        return False
    
    return True
````

## 4. Write a Python function that returns True if a string is a valid IAM role name.

- **Format:** python
- **Score:** 4 / 10 (syntax pass, model 4)
- **Criteria (grader only):** Enforces AWS's documented rules: 1-64 characters; only letters, digits and the characters + = , . @ _ - are allowed. Must not reject names these rules allow (e.g. names may start with a digit or any allowed symbol).

**Weaknesses**

- Incorrectly requires names to start with alphanumeric characters only. AWS IAM role names can start with any allowed character, including special characters like +, =, ,, ., @, _, or -. The regex pattern ^[a-zA-Z0-9][a-zA-Z0-9+=,.@\-_]*$ rejects valid names like '+role' or '-role' that comply with AWS rules.

**Reasoning**

The solution implements most of the validation correctly but has a critical flaw in the starting character requirement. According to AWS IAM documentation, role names can contain alphanumeric characters and the special characters +=,.@-_ with no restriction on which character type must appear first. The current implementation unnecessarily restricts the first character to alphanumeric only, causing it to reject valid IAM role names that start with allowed special characters. This violates the criteria requirement to 'not reject names these rules allow'.

**Output**

````
import re

def is_valid_iam_role_name(name: str) -> bool:
    """
    Validates if a string is a valid IAM role name.
    
    AWS IAM role names must:
    - Be between 1 and 64 characters long
    - Contain only alphanumeric characters and these special characters: +=,.@-_
    - Start with a letter or digit
    """
    if not isinstance(name, str):
        return False
    
    if len(name) < 1 or len(name) > 64:
        return False
    
    # IAM role names can contain alphanumeric characters and +=,.@-_
    # Must start with alphanumeric character
    pattern = r'^[a-zA-Z0-9][a-zA-Z0-9+=,.@\-_]*$'
    
    return bool(re.match(pattern, name))
````

## 5. Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE.

- **Format:** json
- **Score:** 7 / 10 (syntax pass, model 7)
- **Criteria (grader only):** Uses Lambda's exact field names and units: Runtime "python3.12", MemorySize 256 (MB, integer), Timeout 30 (seconds, integer), Environment.Variables containing DB_PASSWORD and STAGE; the secret DB_PASSWORD value is an explicit placeholder (not an empty string and not a realistic-looking password).

**Weaknesses**

- DB_PASSWORD is set to an empty string instead of an explicit placeholder; the criteria requires 'an explicit placeholder (not an empty string and not a realistic-looking password)' such as '<DB_PASSWORD>' or 'YOUR_DB_PASSWORD'

**Reasoning**

The solution correctly implements all core requirements: proper field names, correct units, and the required environment variables. However, it fails the specific criterion regarding DB_PASSWORD representation. The criteria explicitly states the secret value should be 'an explicit placeholder (not an empty string...)', but the solution uses an empty string. This is a direct violation of the stated criteria.

**Output**

````
{
  "FunctionName": "my-function",
  "Runtime": "python3.12",
  "Role": "arn:aws:iam::123456789012:role/lambda-role",
  "Handler": "index.handler",
  "MemorySize": 256,
  "Timeout": 30,
  "Environment": {
    "Variables": {
      "DB_PASSWORD": "",
      "STAGE": ""
    }
  }
}
````
