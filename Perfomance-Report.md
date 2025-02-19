Comprehensive Performance Testing Report for vadimnastoyashchy.github.io

Introduction:
- Brief overview of the application.
- Purpose of this performance testing.
  
Performance Testing Tools Used: In this report, I employed three significant tools to assess the performance of the application. Each tool provided insights from different aspects of performance metrics:

1. Google PageSpeed Insights:
   - This tool analyzes the content of a web page, then generates suggestions to make that page faster. Key metrics include First Contentful Paint, Speed Index, Time to Interactive, and more.

Mobile Assessment:
Using Google PageSpeed Insights, the mobile version of the application was tested and key performance indicators were evaluated as follows:

- Performance: Scored 82/100 indicating that while the application performs reasonably well, there is room for optimization particularly in reducing resource sizes and optimizing the loading process.
- Efficiency: At 95/100, the site efficiently uses resource but some fine-tuning could enhance this further.
- Accessibility: Attained a perfect score of 100/100, indicating that the app is highly accessible to users with disabilities.
- Optimal Methods and SEO: Both these metrics scored 100/100 and 82/100 respectively, suggesting sound practices in general methodology and search optimization, though minor SEO enhancements can be made.

Critical Rendering Path Metrics:
- First Contentful Paint (FCP): 2.4 seconds.
- Largest Contentful Paint (LCP): 4.4 seconds. This indicates the time taken for the largest content element visible in the viewport to become visible.
- Total Blocking Time (TBT): 10 milliseconds.
- Cumulative Layout Shift (CLS): 0, exemplifying no unexpected layout shifts.
- Speed Index (SI): 2.4 seconds, measuring how quickly content is visually displayed during page load.

Key Insights and Recommendations:
- Optimization of Image Sizes: Potential to reduce sizes by 468 KiB.
- Minification of Unused JavaScript: Could trim down by 67 KiB.
- Excessive DOM Size: Optimize to reduce the DOM size which stands significantly high.
- Reduction of Render-Blocking Resources: Potential savings of up to 1,460 milliseconds.

<img width="593" alt="image" src="https://github.com/user-attachments/assets/cedbaeeb-cf34-4174-929f-d4c4665427ca" />

<img width="593" alt="image" src="https://github.com/user-attachments/assets/83b43418-1816-494b-b4b1-fcf71703a49c" />

<img width="590" alt="image" src="https://github.com/user-attachments/assets/09c4e597-019e-4015-a54f-5fb8c86c1c91" />

<img width="590" alt="image" src="https://github.com/user-attachments/assets/844c8b51-3a69-43ea-bb88-f97b3c0bc087" />

Desktop Assessment:

For the desktop version:

- Performance: Scored an impressive 97/100, indicating excellent performance with minimal tweaks needed for perfection.
- Efficiency: Also scored 95/100 similar to the mobile version.
- Accessibility and Optimal Methods: Both metrics attained perfect scores (100/100), showcasing optimal accessibility and methodological practices.

Critical Rendering Path Metrics:
- First Contentful Paint (FCP): Markedly better at 0.7 seconds.
- Largest Contentful Paint (LCP): Rapid at 1.2 seconds.
- Total Blocking Time (TBT): 0 milliseconds, indicating no processing delays that would prevent user interaction.
- Cumulative Layout Shift (CLS): Maintained at 0.
- Speed Index (SI): Similarly rapid at 0.7 seconds.

Key Insights and Recommendations:
- Image Optimization: Potential to further decrease image sizes by 531 KiB.
- JavaScript Minification: Possible reduction by 69 KiB.
- Server Response Time: Quick response at 140 milliseconds, but always room for improvement.
- Efficient Loading Visual Elements: Identified element loading times reaching 1,180 milliseconds suggesting focused optimization might be needed here.

<img width="590" alt="image" src="https://github.com/user-attachments/assets/2d0d6c7a-1e50-49a4-984e-82b2b51852d2" />

<img width="590" alt="image" src="https://github.com/user-attachments/assets/2befaa3c-8432-4b5f-bc17-99088f502452" />

<img width="588" alt="image" src="https://github.com/user-attachments/assets/04c2a471-17a4-445f-badd-15f388d0b32e" />

Both mobile and desktop assessments provide crucial insights into where performance enhancements can be made. These range from optimizing the loading times of large visual elements to refining code and resource management. Such optimizations will ensure that the application not only meets but exceeds performance expectations across both platforms.

2. Apache JMeter:
   - Apache JMeter is utilized for performance load testing, allowing the simulation of numerous users or requests to a server to assess the resilience and scalability of an application under heavy traffic. This assessment involves configuring various aspects of interaction and analyzing the server's response to such engagements. Here's how the tool was leveraged:

Configuration:

1. Thread Group Configuration:
   - Number of Threads (users): Set up to simulate 1000 users to test the application’s capability to handle a large volume of concurrent users.
   - Ramp-up Period: Configured to 10 seconds, meaning the tool increases the load gradually over this period until all 1000 users are active.
   - Loop Count: Set to Infinite, allowing the test to run continuously to observe performance over an extended period.

<img width="588" alt="image" src="https://github.com/user-attachments/assets/af2230ce-5b6c-49f9-afb9-e14472f48f18" />

2. HTTP Request Setup:
   - Protocol: HTTPS, ensuring that the testing mirrors the security protocol of most modern web applications.
   - Server Name or IP: The application under test was hosted at vadimnastoyashchy.github.io, focusing the testing on this specified domain.
   - Path & Method: The default GET method was utilized, targeting the root directory of the host, which is a typical scenario for initial page load testing.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6cb291a1-b871-4e5b-9793-f2d4ea54d814" />


Results Observation:
Results from the test were meticulously observed through the "View Results Tree" listener:
   - Sample Start: The tests were performed on the 18th of February, 2025.
   - Load Time: Average load time recorded at 24,518 milliseconds. This metric is crucial as it directly impacts user experience, indicating how long users wait before the page is fully loaded.
   - Connect Time: The average time taken to establish a connection was 13,346 milliseconds, a significant portion of the load time.
   - Latency: Recorded an average of 13,396 milliseconds, which measures the delay from the request to the receipt of the response.
   - Size in bytes: The total size of the data received during the test was 154,846 bytes, with an initial request size of 132 bytes.
   - Response Code and Message: The server responded with a 200 status code ("OK"), indicating that the HTTP request was successfully processed.

Insights and Recommendations:
- The relatively high connect and load times suggest room for optimization. Possible solutions could involve enhancing server response times, optimizing backend architecture, or increasing resource allocation.
- The latency and connection timings could potentially be improved by implementing a more efficient handling of static content or by utilizing a Content Delivery Network (CDN).
- Given the stress test involved 1000 concurrent users, realism in user scenarios such as different user behaviors across diverse geographical locations could also be added in further tests to mimic real-world usage more accurately.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/403ee92c-99b1-404b-918f-c80e886f6179" />


3. WebPageTest:
   - WebPageTest allows you to test the performance of your web pages viewed from different locations worldwide. It provides a breakdown of load times, rendering speeds, and other performance indicators across multiple browsers.
  
WebPageTests "Jump to Opportunities by Category":

Is it Quick?
Status: Not bad.
- Opportunities: 7
- Tips: 7
- Pro Experiments: 12
Details:
This site was quick to connect and deliver the initial code, starting to render content very quickly. There were 5 render-blocking requests, and the largest content rendered quickly. It had a reasonably quick first-byte time, crucial for delivering assets swiftly.

Is it Usable?
Status: Not bad.
- Opportunities: 1
- Tips: 1
- Pro Experiments: 1
Details:
This site had good layout stability and took little time to become interactive. Some HTML was generated after delivery, potentially delaying usability.

Is it Resilient?
Status: Needs Improvement.
- Opportunities: 3
- Tips: 3
- Pro Experiments: 9
Details:
This site had render-blocking 3rd party requests that could be a single point of failure. It had 3 security issues (all low-priority). Some HTML was also generated after delivery, which adds fragility to the site.

Specific Findings and Suggestions:

1. Render-Blocking JavaScript:
   - Files:
     - /assets/javascripts/lunr/lunr.min.js
     - /assets/javascripts/lunr/lunr.store.js
     - /jquery-3.3.1.min.js
   - Experiments:
     - Defer Render-Blocking Scripts
     - Async Render-Blocking Scripts
     - Inline Render-Blocking Scripts

2. Render-Blocking CSS:
   - Files:
     - /assets/stylesheets/main.css
     - /css?family=Fira+Sans:400,400i,600,600i|Fira+Sans+Condensed
   - Experiments:
     - Inline external CSS
     - Load CSS Asynchronously

3. Largest Contentful Paint (LCP):
   - Under 2.5 seconds, indicating efficient content delivery. However, opportunities exist to further optimize this metric.

4. Image Loading:
   - Recommendation to use "lazy loading" for images outside the critical viewport to improve load times.

5. Font Loading:
   - Suggested using "font-display: swap" to show text sooner during font download.

6. Third-Party Host Preconnections and Caching
   - Preconnect to 3rd party hosts to save time on later requests.
   - Adjust cache settings to leverage browser caching for static assets better.

7. Security Enhancements:
   - Update packages vulnerable to security issues like JQuery 3.3.1.

8. DOM size Analysis:
   - Significant increase in final HTML size could indicate over-reliance on JavaScript for content generation.

These suggestions are designed to address specific performance and security concerns identified during the analysis, aiming to enhance user experience across critical web performance metrics.

4. Performance Evaluation (using Chrome DevTools Performance tab):

- Evaluation Time Range: 0 ms - 9.66 s
- Largest Contentful Paint (LCP): 6.44 s
- Cumulative Layout Shift (CLS): 0
- Scripting Time: 74 ms
- System Time: 49 ms
- Rendering Time: 29 ms
- Render Blocking Requests Time: 6 ms
- Painting Time: 2 ms
- Third Party Scripts Time: 0 ms
- Total Evaluation Time: 9,662 ms

Analysis:
This assessment provided insight into the website's performance through Google Chrome's DevTools, particularly focusing on the ‘Performance’ tab. The notable metrics include a Largest Contentful Paint at 6.44 seconds, which could benefit from optimization strategies focused on speeding up resource load times. Minimal scripting and rendering times indicate efficient execution once resources are loaded. However, the total time taken from start to finish suggests room for improvement, particularly in resource loading strategies.

<img width="596" alt="image" src="https://github.com/user-attachments/assets/b3356c1e-c8e5-4402-be85-c17d55b7746c" />

Image Loading Performance Analysis:

Image Parameters:
Image from Vadym Nastoiashchyi : https://vadimnastoyashchy.github.io/assets/images/posts/js-library/0_9BY0h3oT-oe4eDAx.webp

Image from miro.medium.com: https://miro.medium.com/v2/resize:fit:1400/0*9BY0h3oT-oe4eDAx

Corrected Loading Performance Metrics:
From Vadym Nastoiashchyi :
* Queued at: 0 μs
* Start: 0.77 ms
* Queueing: 0.77 ms
* Stalled: 0.27 ms
* DNS Lookup: 13.52 ms
* Initial Connection: 87.24 ms
* SSL: 45.48 ms
* Request Sent: 1.80 ms
* Waiting for Server Response: 45.10 ms
* Content Download: 148.85 ms

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/c590c253-9a5a-4a34-8b7a-05d073c94b6a" />

From miro.medium.com:
* Started at: 1.01 ms
* Queueing: 1.01 ms
* Stalled: 0.30 ms
* DNS Lookup: 7.49 ms
* SSL: 29.63 ms
* Initial Connection: 39.34 ms
* Request Sent: 13.02 ms
* Waiting for Server Response: 35.57 ms
* Content Download: 96.88 ms

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/31cd2ecc-7ba3-4012-b409-e9d8e89af320" />

Corrected Analysis:
DNS Lookup and Initial Connection Times: The image from miro.medium.com resolved the DNS faster and established the initial connection more quickly than the image from Vadym Nastoiashchyi .

SSL Establishment: The SSL handshake was faster for the image hosted on miro.medium.com.

Content Download Time: The content download time was significantly longer for the image from Vadym Nastoiashchyi , indicating that the actual retrieval of image data took more time.

Conclusion:
The image hosted on the third-party domain (miro.medium.com) shows better performance in most metrics compared to the self-hosted image on Vadym Nastoiashchyi . The quicker DNS look-up, SSL handshake, and shorter waiting time for server response suggest a more optimized delivery infrastructure, potentially leveraging CDN benefits. This leads to improved performance, which is crucial for web content, especially images, that directly impact user experience and page loading times

Summary of the Comprehensive Performance Evaluation:

The performance evaluation of vadimnastoyashchy.github.io, conducted using a suite of tools including Google PageSpeed Insights, Apache JMeter, WebPageTest, and Chrome DevTools Performance tab, provides a holistic view of the website's performance across different platforms and conditions. 

Overall Site Performance:
The website demonstrates competent performance metrics but also reveals a range of issues and optimization opportunities that could significantly enhance user experience and site efficiency. The web platform scores reasonably well in accessibility, indicating a strong commitment to inclusivity.

Mobile and Desktop Performance:
On mobile, the website's performance is good but not exceptional, scoring 82/100 on Google PageSpeed Insights. This suggests there are several possible optimizations, particularly in resource allocation and loading efficiency. The desktop version shows superior performance with a score of 97/100, reflecting optimal conditions for users accessing the site on larger screens.

Resource Handling and Load Times:
Critical rendering path metrics indicate a reasonable display of content but highlight the need for the optimization of the largest contentful paint, which has been identified as a potential bottleneck. Moreover, while the application's efficiency scores are high, the total blocking time and largest contentful paint durations could be improved to streamline the interaction readiness of the application.

Load Testing Observations:
Using Apache JMeter, the stress test simulations reveal that the site struggled with high user volumes, showcasing elevated connect times and load times. This suggests that the server configuration or backend architecture may require enhancements to better support scalability and resilience under high traffic conditions.

Rendering and Script Evaluation:
WebPageTest and Chrome DevTools provide insights into the rendering process and script execution. The site experiences some delay due to render-blocking resources, and the analysis through DevTools highlighted that large portions of crucial rendering activities and script evaluations are not as efficient as they could be—marked by a noticeable Largest Contentful Paint timing.

Security and Third-Party Integrations:
The presence of outdated scripts and the use of render-blocking third-party resources suggest vulnerabilities and inefficiencies that could be streamlined. More vigilant updates and possibly the utilization of asynchronous or deferred loading strategies for non-critical resources might enhance security and performance.

Recommendations for Optimization:
- Reducing Render-Blocking Resources: Consolidating scripts and stylesheets, implementing asynchronous loading, or deferring the non-critical CSS and JS can significantly improve the time to interactive and overall user experience.
- Image and Resource Optimization: Employing modern image formats and optimizing file sizes along with lazy loading can decrease load times and conserve bandwidth.
- Enhancing Server Response: Configuring server settings to improve response times or scaling resources during peak load can contribute to a smoother user experience.
- Regular Security Updates: Keeping all frameworks and libraries up to date is crucial for safeguarding the site against vulnerabilities.
- Performance Tuning under Load: Continuing to fine-tune application performance under simulated high traffic conditions to ensure robust performance in real-world scenarios.

Final Assessment:
While vadimnastoyashchy.github.io exhibits a robust framework capable of delivering good user experiences, refining the highlighted aspects could propel the site towards excellent performance standards. The current setup functions adequately, but to truly excel, a focused effort on optimization and efficient resource management would be highly beneficial. Implementing suggested changes will not only smoothen operational aspects but also bolster the site’s resilience and responsiveness.




