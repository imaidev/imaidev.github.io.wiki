###创建TrustManager
通过重写验证方法，取消检测SSL
```
X509TrustManager xtm = new X509TrustManager() {
    @Override
    public void checkClientTrusted(X509Certificate[] arg0, String arg1)
	throws java.security.cert.CertificateException {
    }
    @Override
    public void checkServerTrusted(X509Certificate[] arg0, String arg1)
	throws java.security.cert.CertificateException {
    }
    @Override
    public X509Certificate[] getAcceptedIssuers() {
	return new X509Certificate[]{};
    }};
```
###声明SSL上下文
```
try{
    SSLContext context = SSLContext.getInstance("TLS");
    context.init(null, new TrustManager[]{xtm}, null);
    SSLConnectionSocketFactory scsf = new SSLConnectionSocketFactory(context, NoopHostnameVerifier.INSTANCE);
    RequestConfig defaultConfig = RequestConfig.custom().setCookieSpec(CookieSpecs.STANDARD_STRICT)
                                     .setExpectContinueEnabled(true)
                                     .setTargetPreferredAuthSchemes(Arrays.asList(AuthSchemes.NTLM, AuthSchemes.DIGEST))
		    	             .setProxyPreferredAuthSchemes(Arrays.asList(AuthSchemes.BASIC)).build();
    Registry<ConnectionSocketFactory> sfr = RegistryBuilder.<ConnectionSocketFactory>create()
		    			               .register("http", PlainConnectionSocketFactory.INSTANCE)
		    			               .register("https", scsf).build();
    PoolingHttpClientConnectionManager pcm = new PoolingHttpClientConnectionManager(sfr);
}catch(NoSuchAlgorithmException e){
    e.printStackTrace();
} catch (KeyManagementException e) {
    e.printStackTrace();
}
```
###建立连接,发送请求
```
try{
    CloseableHttpClient chc = HttpClients.custom().setConnectionManager(pcm).setDefaultRequestConfig(defaultConfig).build();
    HttpGet hg = new HttpGet("https://github.com/");
    CloseableHttpResponse chr = chc.execute(hg);
    System.out.println(EntityUtils.toString(chr.getEntity()));
    chr.close();
    chc.close();
}catch(IOException e) {
    e.printStackTrace();
}
```
