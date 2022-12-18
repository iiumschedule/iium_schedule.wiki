Frequent questions I've been receiving are
- How were you able to get the schedule information (subject, lecturer's name etc.)?
- Do you have access to IIUM database?
- and so on..

*Let's go back in time when I first created this project..*

IIUM Schedule App. The idea is simple, you put in the course code, the app figures out the rest by itself. 'By itself' here means
the app needs to get the data from somewhere, right? So, at that time, in my mind, only have two options:
- Using HTTP API
- `GET` the website and parse the HTML

**First option:** Using API (if available). This is the most easiest solution IMO, you just request the data and khalas, you have the data.
FWIW, there is no public API that I can use. So, I tried to find the API, like I did [JAKIM e-solat](https://www.e-solat.gov.my/), I
opened the DevTools and watch for outgoing request, hoping to find an API that returns a JSON response. But, I didn't find any.

Then, I started looking further, to see if there is someone who already makes the API, but, I couldn't find any.

**Second option:** Parse the HTML. Well, if you `GET` request to the website, you'll see a response returned in an HTML format. I tried to figure out how
I could parse the data for weeks. Fortunately, PlashSpeed-Aiman came to the rescue.

_I want to write more that I don't have much time as for now. I Will come back to this whenever I have time._