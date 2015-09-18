Parse Network Interceptor is a powerful mechanism which allows you to monitor the REST http requests and responses between Parse SDK and Parse Server.

The following diagram outlines how it works:

[[images/ParseInterceptor_overview.png]]

It is a layer between Parse SDK and Parse Sever. We expose the REST http requests and responses to you so you can monitor them and see what is going on.

Please check our other pages to see how to use the [`ParseLogInterceptor`](../ParseLogInterceptor), [`ParseStethoInterceptor`](../ParseStethoInterceptor) and write your own implementation of [`ParseNetworkInterceptor`](../Custom-Interceptor).