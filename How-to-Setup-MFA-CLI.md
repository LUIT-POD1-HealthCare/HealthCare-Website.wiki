1. Go to your user account in the top right corner and click Security Credentials.

![user account](https://miro.medium.com/v2/resize:fit:640/format:webp/1*cLM3gJiI1ucjgDXZpIK3WA.png)

2. Navigate to the Access Keys section and click the Create access key button. I recommend downloading the file since you won’t be able to view it again.

![access keys](https://miro.medium.com/v2/resize:fit:720/format:webp/1*2VkC83bjZ0ktCsZfHhHUPA.png)

3. Create a new profile in .aws/credentials for your new AWS user account (e.g. lcollins) assigned by your customer.

![profile](https://miro.medium.com/v2/resize:fit:640/format:webp/1*9_J-y3xYQrgbGXbGgyfzYw.png)

4. Run aws sts get-session-token --profile my-profile --serial-number arn:aws:iam::<account-id>:mfa/<mfa-device-name> --token-code <mfa-token-code> to generate temporary AccessKeyId, SecretAccessKey, and SessionToken.

![get session token](https://miro.medium.com/v2/resize:fit:720/format:webp/1*v_1SEJjqmDpJ8tOQpYMVWw.png)

5. Run aws configure --profile <your profile name> set aws_session_token <your temp session token you just generated> to configure a temporary session key for your profile.

![aws session token](https://miro.medium.com/v2/resize:fit:720/format:webp/1*X3lnNJiqcDX0LmxKCDtCdw.png)

6. Create environment variables using AWS_ACCESS_KEY_ID, AWS_ACCESS_KEY, AWS_SESSION_TOKEN you just created so that Terraform and use AWS API to create AWS resources. 

**Windows machine**

$env:AWS_ACCESS_KEY_ID="your temp access key"

$env:AWS_SECRET_ACCESS_KEY="your temp secret access key"

$env:AWS_SESSION_TOKEN="your temp session token"

**Linux machine**

export AWS_ACCESS_KEY_ID="your temp access key"

export AWS_SECRET_ACCESS_KEY="your temp secret access key"

export AWS_SESSION_TOKEN="your temp session token"

