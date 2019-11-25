### AWS IOT Core
### Cloud based 
1. http
2. web sockets
3. MQTT - device publish information - MQTT Topics

### Terminology
1. Policy
2. Rules Engine - filter, add, transform: 
3. Amazon services: Lambda, Kenesis, S3, DynamoDB 

### Certificates for a thing
1. Device certificate
2. Public Key
3. Private Key
4. Root CA for AWS IoT

### Rules actions:
1. Invoke lambda function
2. Put object in S3 bucket
3. Insert/update DynamoDB 
4. Publish to a SNS topic
5. Publish to Amazon Kinesis Stream
6. Publish to firehose

* Actions incur charges

### Rule
1. SELECT * FROM TOPIC WHERE <action>
2. SELECT * FROM sensors/telemetry WHERE battery_level < 15 Action: Invoke Lambda lowBatteryNotify()
3.
### Device Shadow
1. Persistent Virtual Version of each device
2. When offline: persists the latest state and desired target state
3. REST api for each shadow
4. Can set the Target State of the Device

### Key Concepts
1. Authentication
2. Authorization
3. SDK/FreeRTOS/AWS GreenGrass

### Authentication
1. Transport Layer Security: X.509 certificates
2.
3.

### [PGP Encryption](https://youtu.be/CHi2RclGvIM)
1. Joe to Bob 
2. Joe Generates public/private key. - Joe keeps private key, sends public key.
3. - Bob receives Joe's public key. Bob sends message encrypted with Joe's public key.
4. Joe decrypts message using private key.

### [Public Key Cryptography](https://youtu.be/rLiEA06Bcic)
1. HTTPS - used to be SSL, now it is TLS (same idea, new name)
2. The basic idea is the same: RSA or Diffy Hellman Merkel
3. Asymmetric encryption: RSA was the first one

### X509 Certificates
1. X.509 certificates contain name of the device and public key.
2. Private key is stored in the secure storage on a device. 
2. Is the IoT certificate
3. The IoT Certificate must be signed by a CA Certificate
4. A CA Certificate must exist for creation of device certificates 

### Policy 
1. An AWS IoT policy is a JSON document that contains one or more policy statements. Each statement contains:
* Effect, which specifies whether the action is allowed or denied.
* Action, which specifies the action the policy is allowing or denying.
* Resource, which specifies the resource or resources on which the action is allowed or denied.
2. IOT Device Policy
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iot:*"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
```