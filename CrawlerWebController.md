_lib/controller/class.CrawlerWebController.php

CrawlerWebController => [[ThinkUpAuthAPIController]] => [[ThinkUpAuthController]] => [[ThinkUpController]]

##authControl

If APICall, then content type is 'app/json', otherwise 'text/html' with a view as "crawler.run-top.tpl" plus crawler messages plus "crawler.run-bottom.tpl".

authControl => runRegisteredPluginsCrawl() => emitObjectFunction('crawl') => object_function_callbacks


