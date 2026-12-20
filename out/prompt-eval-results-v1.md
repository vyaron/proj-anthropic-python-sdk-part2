# Prompt Eval Results - v1

- **Model:** `claude-haiku-5-5`
- **Prompt version:** `v1`
- **Generated:** 2026-12-18 19:37
- **Test cases:** 5
- **Average score:** 7.40 / 10
- **Scoring:** grader score, or 0 if the output fails the syntax check

| # | Format | Score | Syntax | Model | Task |
| --- | --- | --- | --- | --- | --- |
| 1 | regex | 7 | pass | 7 | Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts. |
| 2 | regex | 4 | pass | 4 | Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB". |
| 3 | python | 7 | pass | 7 | Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket. |
| 4 | python | 10 | pass | 10 | Write a Python function that returns True if a string is a valid IAM role name. |
| 5 | json | 9 | pass | 9 | Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE. |

## 1. Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts.

- **Format:** regex
- **Score:** 7 / 10 (syntax pass, model 7)
- **Criteria (grader only):** Anchored at both ends; captures partition, service, region, account ID and resource as named groups; partition is aws, aws-cn or aws-us-gov; region and account ID may be empty (as in arn:aws:s3:::my-bucket); account ID, when present, is exactly 12 digits; resource may contain '/' and ':'.

**Weaknesses**

- The account alternation permits the literal 'aws' in addition to 12 digits, which contradicts the criteria that an account ID, when present, must be exactly 12 digits; the redundant empty alternative plus the outer '?' is also untidy
- The partition pattern aws[a-zA-Z-]* is looser than the required aws, aws-cn, aws-us-gov set and would accept values like aws-iso

**Reasoning**

The regex correctly parses the standard ARN structure, handles the examples given, and captures all required named groups with resource allowing '/' and ':'. It deviates from the stated criteria by allowing 'aws' as an account value and by using a broader partition pattern than specified, so it is not fully compliant despite being functionally solid.

**Output**

````
^arn:(?P<partition>aws[a-zA-Z-]*):(?P<service>[a-zA-Z0-9-]+):(?P<region>[a-zA-Z0-9-]*):(?P<account>[0-9]{12}|aws|)?:(?P<resource>[^:/]+(?:[:/].*)?)$
````

## 2. Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB".

- **Format:** regex
- **Score:** 4 / 10 (syntax pass, model 4)
- **Criteria (grader only):** Anchored at both ends; captures request ID, duration, billed duration, memory size, max memory used and init duration as named groups; durations may be decimal; the 'Init Duration: N ms' field is optional because Lambda only adds it on cold starts, so lines with and without it both match.

**Weaknesses**

- Not anchored with ^ or $, which the criteria require at both ends.
- Does not capture an init_duration named group, and the optional 'Init Duration: N ms' field is not handled.

**Reasoning**

The regex correctly extracts the five core metrics from the example line and tolerates decimal durations. It fails two stated criteria: it lacks start and end anchors, and it omits the init duration named group. Because the pattern is unanchored and has no optional Init Duration section, it would still match lines with Init Duration, but it would not capture that metric as the criteria require.

**Output**

````
REPORT RequestId: (?P<request_id>[0-9a-fA-F-]+)\s+Duration: (?P<duration>\d+(?:\.\d+)?) ms\s+Billed Duration: (?P<billed_duration>\d+) ms\s+Memory Size: (?P<memory_size>\d+) MB\s+Max Memory Used: (?P<max_memory_used>\d+) MB
````

## 3. Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket.

- **Format:** python
- **Score:** 7 / 10 (syntax pass, model 7)
- **Criteria (grader only):** Enforces AWS's documented rules: 3-63 characters; only lowercase letters, digits, dots and hyphens; begins and ends with a letter or digit; no two adjacent dots; not formatted as an IP address (e.g. 192.168.5.4); does not start with 'xn--' or 'sthree-'; does not end with '-s3alias' or '--ol-s3'. Must not reject names these rules allow (e.g. consecutive hyphens are allowed).

**Weaknesses**

- Does not reject dashes adjacent to periods (e.g., 'my-.bucket' or 'my.-bucket'), which AWS documents as invalid, so it accepts some invalid names.

**Reasoning**

The solution handles nearly all documented AWS rules correctly: length, character set, start/end characters, no adjacent dots, not an IP address, and the reserved prefixes and suffixes. It correctly allows consecutive hyphens. The main gap is that it accepts hyphens next to periods, which AWS documents as invalid. The additional prefix and suffix checks are real documented rules, not unrequested additions.

**Output**

````
def is_valid_s3_bucket_name(name):
    import re

    if not isinstance(name, str):
        return False
    if len(name) < 3 or len(name) > 63:
        return False
    if not re.fullmatch(r'[a-z0-9][a-z0-9.-]*[a-z0-9]', name):
        return False
    if '..' in name:
        return False
    if re.fullmatch(r'\d{1,3}(\.\d{1,3}){3}', name):
        return False
    if name.startswith(('xn--', 'sthree-', 'sthree-configurator', 'amzn-s3-demo-')):
        return False
    if name.endswith(('-s3alias', '--ol-s3', '.mrap', '--x-s3', '--table-s3')):
        return False
    return True
````

## 4. Write a Python function that returns True if a string is a valid IAM role name.

- **Format:** python
- **Score:** 10 / 10 (syntax pass, model 10)
- **Criteria (grader only):** Enforces AWS's documented rules: 1-64 characters; only letters, digits and the characters + = , . @ _ - are allowed. Must not reject names these rules allow (e.g. names may start with a digit or any allowed symbol).

**Reasoning**

The solution correctly enforces AWS's documented 1-64 character limit and the allowed symbol set, and it does not wrongly reject names starting with digits or symbols. The fullmatch anchoring is correct. The only nit is importing re inside the function, which is a style choice and not a correctness issue.

**Output**

````
def is_valid_iam_role_name(name):
    import re
    if not isinstance(name, str):
        return False
    return re.fullmatch(r'[A-Za-z0-9+=,.@_\-]{1,64}', name) is not None
````

## 5. Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE.

- **Format:** json
- **Score:** 9 / 10 (syntax pass, model 9)
- **Criteria (grader only):** Uses Lambda's exact field names and units: Runtime "python3.12", MemorySize 256 (MB, integer), Timeout 30 (seconds, integer), Environment.Variables containing DB_PASSWORD and STAGE; the secret DB_PASSWORD value is an explicit placeholder (not an empty string and not a realistic-looking password).

**Weaknesses**

- STAGE is set to 'dev', a concrete value the task did not specify, though it is harmless

**Reasoning**

The configuration matches every requirement in the task and criteria: Python 3.12 runtime, 256 MB memory, 30 second timeout, and both required environment variables. The DB_PASSWORD value is an obvious placeholder (REPLACE_WITH_SECURE_VALUE), satisfying the requirement that it not be empty or realistic. The additional fields (FunctionName, Role, Handler) are extras that do not violate the criteria and are not penalized. The only minor point is the assumed STAGE value, which is reasonable.

**Output**

````
{
  "FunctionName": "my-python-function",
  "Runtime": "python3.12",
  "Role": "arn:aws:iam::123456789012:role/lambda-execution-role",
  "Handler": "lambda_function.lambda_handler",
  "MemorySize": 256,
  "Timeout": 30,
  "Environment": {
    "Variables": {
      "DB_PASSWORD": "REPLACE_WITH_SECURE_VALUE",
      "STAGE": "dev"
    }
  }
}
````
