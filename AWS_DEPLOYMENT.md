# Week 6 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `ServiceCalc` to **AWS Elastic Beanstalk (.NET 8 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Nischal Kumar Shrestha
- **Student ID:** c7576168
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://wcf-calc-week6-env.eba-babep3pp.ap-southeast-2.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://wcf-calc-week6-env.eba-babep3pp.ap-southeast-2.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes

## Reflection & Observations
1. In `ServiceCalc/Program.cs`, `UseDefaultFiles` maps `default.html` as the root default file served by `UseStaticFiles()`. Because Elastic Beanstalk's load balancer and environment health monitor probe `/` by default, `wwwroot/default.html` ensures `GET /` returns `HTTP 200 OK` (769 bytes) rather than `404` on a SOAP-only endpoint (`/Service1.svc`), keeping the environment in `Health: Ok`.
2. Running `dotnet run --project ClientCalc` against `http://wcf-calc-week6-env.eba-babep3pp.ap-southeast-2.elasticbeanstalk.com/Service1.svc` with inputs `9` and `2` returned: `Add(9, 2) = 11`, `Subtract(9, 2) = 7`, `Multiply(9, 2) = 18`, `Divide(9, 2) = 4.5`, `Power(9, 2) = 81`, and `SquareRoot(9) = 3`.
3. Cross-platform `.NET 8 + CoreWCF` runs natively on Linux (`64bit Amazon Linux 2023`) via Kestrel and `dotnet ServiceCalc.dll` without requiring Windows Server, IIS, or Visual Studio, and supports `<RollForward>LatestMajor</RollForward>` so the same binary ran cleanly on both local `.NET 11.0.101` and Elastic Beanstalk's `.NET 11` Linux platform. By contrast, legacy `.NET Framework 4.8` WCF is Windows-only and tightly coupled to IIS/Windows hosting.
4. The first Elastic Beanstalk deployment (`v1`) failed with `Your source bundle has issues that caused the deployment to fail` because Windows PowerShell's `Compress-Archive` created backslash (`\`) paths inside `servicecalc-eb.zip` (e.g., `wwwroot\default.html`) and Git checked out `Procfile` with CRLF (`\r\n`). Rebuilding `servicecalc-eb.zip` with POSIX forward-slash (`/`) paths and LF (`\n`) line endings in `Procfile` (`v2`) resolved the issue and resulted in `Health: Ok`.
5. Terminating Elastic Beanstalk environments after testing stops all underlying AWS resources (such as the EC2 instance, Elastic IP, and security group), preventing ongoing hourly charges or accidental consumption of AWS Free Tier / lab credits.
