```mermaid
graph TD
    A[VPC 10.0.0.0/16] --> B[Test Subnet 10.0.1.0/24]
    A --> D[Internet Gateway]
    B --> C[EC2 Instance<br/>Test Server Ubuntu]
    D --> E[Internet]
    C --> E
```
