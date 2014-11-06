## setUp

1. select id from plugins;
2. registerCrawlerPlugin;

## testExpandURLsCrawl

1. buildData;
2. use fake Bitly API key and login name;
3. simulateLogin;
4. runRegisteredPluginsCrawl;
5. check extended URLs.