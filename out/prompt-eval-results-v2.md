# Prompt Eval Results - v2

- **Model:** `claude-haiku-5-5`
- **Prompt version:** `v2`
- **Generated:** 2026-12-18 19:38
- **Test cases:** 5
- **Average score:** 9.00 / 10
- **Scoring:** grader score, or 0 if the output fails the syntax check

| # | Format | Score | Syntax | Model | Task |
| --- | --- | --- | --- | --- | --- |
| 1 | regex | 7 | pass | 7 | Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts. |
| 2 | regex | 9 | pass | 9 | Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB". |
| 3 | python | 9 | pass | 9 | Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket. |
| 4 | python | 10 | pass | 10 | Write a Python function that returns True if a string is a valid IAM role name. |
| 5 | json | 10 | pass | 10 | Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE. |

## 1. Write a regular expression that parses an AWS ARN (for example arn:aws:iam::123456789012:role/MyRole or arn:aws:s3:::my-bucket) and extracts its parts.

- **Format:** regex
- **Score:** 7 / 10 (syntax pass, model 7)
- **Criteria (grader only):** Anchored at both ends; captures partition, service, region, account ID and resource as named groups; partition is aws, aws-cn or aws-us-gov; region and account ID may be empty (as in arn:aws:s3:::my-bucket); account ID, when present, is exactly 12 digits; resource may contain '/' and ':'.

**Weaknesses**

- The optional resource_type group misparses resources like S3 object ARNs: arn:aws:s3:::my-bucket/key yields resource_type 'my-bucket' and resource_id 'key', which is misleading.

**Reasoning**

The regex meets the core requirements: it is anchored, captures the named parts, accepts empty region and account, enforces exactly 12 digits for numeric accounts, and permits '/' and ':' in the resource. It also accepts the 'aws' account value that AWS uses for managed resources. The main flaw is the ambiguous resource_type split, which can mislabel bucket names as resource types. The partition pattern is broader than the listed partitions, but that is not a real violation.

**Output**

````
^arn:(?P<partition>aws(?:-[a-z]+)*):(?P<service>[a-z0-9-]+):(?P<region>[a-z0-9-]*):(?P<account>[0-9]{12}|aws|):(?:(?P<resource_type>[^:/]+)[:/])?(?P<resource_id>.+)$
````

## 2. Write a regular expression that extracts the metrics from an AWS Lambda REPORT log line, e.g. "REPORT RequestId: 8f507cfc-1d2e-4697-b07a-ac58fc914c95	Duration: 3.18 ms	Billed Duration: 4 ms	Memory Size: 128 MB	Max Memory Used: 75 MB".

- **Format:** regex
- **Score:** 9 / 10 (syntax pass, model 9)
- **Criteria (grader only):** Anchored at both ends; captures request ID, duration, billed duration, memory size, max memory used and init duration as named groups; durations may be decimal; the 'Init Duration: N ms' field is optional because Lambda only adds it on cold starts, so lines with and without it both match.

**Weaknesses**

- The trailing (?:\t.*)? allows arbitrary extra fields, which is looser than necessary, though harmless for this task.
- The (?P<name>) syntax is Python-specific and would not work unchanged in some other regex flavors.

**Reasoning**

The regex meets the task and every listed criterion: both ends are anchored, all required metrics are captured as named groups, durations accept decimals, and the optional Init Duration group matches both cold-start and warm lines. The field order matches real Lambda REPORT lines. The only issues are a permissive trailing clause and Python-specific named-group syntax, neither of which breaks the requirements.

**Output**

````
^REPORT RequestId: (?P<request_id>[^\t]+)\tDuration: (?P<duration>\d+(?:\.\d+)?) ms\tBilled Duration: (?P<billed_duration>\d+) ms\tMemory Size: (?P<memory_size>\d+) MB\tMax Memory Used: (?P<max_memory_used>\d+) MB(?:\tInit Duration: (?P<init_duration>\d+(?:\.\d+)?) ms)?(?:\t.*)?$
````

## 3. Write a Python function that returns True if a string is a valid name for a new S3 general purpose bucket.

- **Format:** python
- **Score:** 9 / 10 (syntax pass, model 9)
- **Criteria (grader only):** Enforces AWS's documented rules: 3-63 characters; only lowercase letters, digits, dots and hyphens; begins and ends with a letter or digit; no two adjacent dots; not formatted as an IP address (e.g. 192.168.5.4); does not start with 'xn--' or 'sthree-'; does not end with '-s3alias' or '--ol-s3'. Must not reject names these rules allow (e.g. consecutive hyphens are allowed).

**Weaknesses**

- Does not reject the '--table-s3' suffix, which AWS reserves for table buckets rather than general purpose buckets, so this is at most a minor gap.

**Reasoning**

The implementation matches the AWS general purpose bucket naming rules named in the criteria. It enforces length, character set, start/end characters, the no-adjacent-periods rule, IP-address rejection, and the reserved prefixes and suffixes. It does not wrongly reject valid names such as those with consecutive hyphens. The only omission is a suffix reserved for a different bucket type, which is not a general purpose rule, so the solution is essentially complete.

**Output**

````
import re

_NAME_PATTERN = re.compile(r'^[a-z0-9](?:[a-z0-9.-]*[a-z0-9])?$')
_IP_PATTERN = re.compile(r'^\d{1,3}(?:\.\d{1,3}){3}$')


def is_valid_s3_general_purpose_bucket_name(name: str) -> bool:
    """
    Return True if `name` is a valid name for a new S3 general purpose bucket.

    Enforced rules (AWS S3 bucket naming rules for general purpose buckets):
      1. Must be a string.
      2. Length must be between 3 and 63 characters, inclusive.
      3. May contain only lowercase letters, numbers, dots (.), and hyphens (-).
      4. Must begin and end with a lowercase letter or number.
      5. Must not contain two adjacent periods.
      6. Must not be formatted as an IP address (for example, 192.168.5.4).
      7. Must not start with the prefix "xn--".
      8. Must not start with the prefix "sthree-" or "sthree-configurator-".
      9. Must not start with the prefix "amzn-s3-demo-".
     10. Must not end with the suffix "-s3alias".
     11. Must not end with the suffix "--ol-s3".
     12. Must not end with the suffix "--x-s3".

    No AWS API calls are made, so global uniqueness and bucket ownership
    are not checked.
    """
    if not isinstance(name, str):
        return False

    # Rule 2: length
    if not 3 <= len(name) <= 63:
        return False

    # Rules 3 and 4: allowed characters, and alphanumeric start and end
    if not re.fullmatch(_NAME_PATTERN, name):
        return False

    # Rule 5: no adjacent periods
    if '..' in name:
        return False

    # Rule 6: not an IP address format
    if re.fullmatch(_IP_PATTERN, name):
        return False

    # Rules 7-9: reserved prefixes
    for prefix in ('xn--', 'sthree-', 'sthree-configurator-', 'amzn-s3-demo-'):
        if name.startswith(prefix):
            return False

    # Rules 10-12: reserved suffixes
    for suffix in ('-s3alias', '--ol-s3', '--x-s3'):
        if name.endswith(suffix):
            return False

    return True
````

## 4. Write a Python function that returns True if a string is a valid IAM role name.

- **Format:** python
- **Score:** 10 / 10 (syntax pass, model 10)
- **Criteria (grader only):** Enforces AWS's documented rules: 1-64 characters; only letters, digits and the characters + = , . @ _ - are allowed. Must not reject names these rules allow (e.g. names may start with a digit or any allowed symbol).

**Weaknesses**

- Uses ASCII-only character class; \w-style Unicode concerns are avoided, which is fine, but the docstring's claim about leading/trailing hyphens is accurate only as a non-restriction, so no real issue

**Reasoning**

The function enforces AWS's documented RoleName constraints: length 1-64 and allowed characters A-Za-z0-9 plus _+=,.@-. It does not reject names that AWS permits, such as names starting with digits or containing any allowed symbol. The fullmatch usage correctly avoids the trailing-newline pitfall. The solution is concise, correct, and well documented.

**Output**

````
def is_valid_iam_role_name(name):
    """Return True if name is a valid IAM role name, otherwise False.

    Rules enforced (per AWS IAM RoleName constraints):
      R1: The value must be a str.
      R2: Length must be between 1 and 64 characters inclusive.
      R3: Only ASCII upper- and lowercase letters, digits, and the characters
          _ + = , . @ - are permitted. No spaces or other characters.

    Not enforced (not restricted by AWS for role names): leading or trailing
    hyphens/underscores, consecutive special characters, or uniqueness
    (account-level uniqueness requires an AWS API call and is out of scope).
    """
    import re

    if not isinstance(name, str):
        return False
    # R2: length 1-64
    if not 1 <= len(name) <= 64:
        return False
    # R3: allowed character set only; fullmatch avoids trailing-newline acceptance
    return re.fullmatch(r"[A-Za-z0-9_+=,.@-]+", name) is not None
````

## 5. Create the JSON configuration for an AWS Lambda function (the Configuration block of a CreateFunction request) running Python 3.12 with 256 MB of memory, a 30 second timeout, and environment variables DB_PASSWORD and STAGE.

- **Format:** json
- **Score:** 10 / 10 (syntax pass, model 10)
- **Criteria (grader only):** Uses Lambda's exact field names and units: Runtime "python3.12", MemorySize 256 (MB, integer), Timeout 30 (seconds, integer), Environment.Variables containing DB_PASSWORD and STAGE; the secret DB_PASSWORD value is an explicit placeholder (not an empty string and not a realistic-looking password).

**Reasoning**

The configuration block meets every listed criterion: the runtime, memory, and timeout values are correct with the right types and units, and both required environment variables are present under Environment.Variables. The DB_PASSWORD value is an explicit, non-realistic placeholder. The remaining required CreateFunction fields (FunctionName, Role, Handler) are also present as placeholders, which is appropriate for a template. No deviations from the task or criteria were found.

**Output**

````
{
  "FunctionName": "<FUNCTION_NAME>",
  "Runtime": "python3.12",
  "Role": "<EXECUTION_ROLE_ARN>",
  "Handler": "<MODULE_NAME>.<HANDLER_FUNCTION_NAME>",
  "MemorySize": 256,
  "Timeout": 30,
  "Environment": {
    "Variables": {
      "DB_PASSWORD": "<DB_PASSWORD>",
      "STAGE": "<STAGE>"
    }
  }
}
````
