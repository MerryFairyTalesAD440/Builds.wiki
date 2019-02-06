# What is Application Insights?
- Application Insights is an Application Performance Management (APM) service that is included within Azure Monitor.

- Use it to monitor your live web application
  1. It will automatically detect performance anomalies
  2. Diagnose issues and understand what users actually do with your app
  3. Continuously improve performance and usability

# How does Application Insights work?
- Install a small instrumentation package in your app, and set up an Application Insights resource in the Microsoft Azure portal

- The instrumentation monitors your app and sends telemetry data to the portal

![How it works!](https://docs.microsoft.com/en-us/azure/azure-monitor/app/media/app-insights-overview/01-scheme.png)


# What does Application Insights monitor?
It monitors:

* Request rates, response times, and failure rates
    - Find out which pages are most popular, at what times of day, and where your users are. See which pages perform best. If your response times and failure rates go high when there are more requests, then perhaps you have a resourcing problem.

* Dependency rates, response times, and failure rates - 
    - Find out whether external services are slowing you down.
* Exceptions - 
    - Analyse the aggregated statistics, or pick specific instances and drill into the stack trace and related requests. Both server and browser exceptions are reported.
* Page views and load performance - 
   - Reported by your users' browsers.
*  AJAX calls from web pages - 
    - Rates, response times, and failure rates.
* User and session counts.
* Performance counters 
   - from your Windows or Linux server machines, such as CPU, memory, and network usage.
* Host diagnostics 
   - From Docker or Azure.
* Diagnostic 
   - Trace logs from your app - so that you can correlate trace events with requests.
* Custom events and metrics
   - you write yourself in the client or server code, to track business events such as items sold or games won.