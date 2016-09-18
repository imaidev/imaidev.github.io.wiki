jdk自带的X509Certificate类是证书抽象类，提供访问X.509证书所有属性的标准方式，该证书常用于Internet身份验证，如SSL。
因此，可以通过重写验证方法，取消检测SSL，来实现无证书发送https请求。
###下载引用jar包
下载httpclient4.5.X版本jar包[官网](http://hc.apache.org/downloads.cgi)
```
httpcore-4.4.5.jar
httpclient-4.5.jar
```
###引用类
```
//jdk
import java.io.IOException;
import java.security.KeyManagementException;
import java.security.NoSuchAlgorithmException;
import java.security.cert.CertificateException;
import java.security.cert.X509Certificate;
import java.util.Arrays;
import javax.net.ssl.SSLContext;
import javax.net.ssl.TrustManager;
import javax.net.ssl.X509TrustManager;

//httpclient
import org.apache.http.client.config.AuthSchemes;
import org.apache.http.client.config.CookieSpecs;
import org.apache.http.client.config.RequestConfig;
import org.apache.http.client.methods.CloseableHttpResponse;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.config.Registry;
import org.apache.http.config.RegistryBuilder;
import org.apache.http.conn.socket.ConnectionSocketFactory;
import org.apache.http.conn.socket.PlainConnectionSocketFactory;
import org.apache.http.conn.ssl.NoopHostnameVerifier;
import org.apache.http.conn.ssl.SSLConnectionSocketFactory;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.impl.conn.PoolingHttpClientConnectionManager;
import org.apache.http.util.EntityUtils;
```
###创建TrustManager
重写验证方法，取消检测SSL：
```
X509TrustManager xtm = new X509TrustManager() {
    @Override
    public void checkClientTrusted(X509Certificate[] arg0, String arg1)
	throws CertificateException {
    }
    @Override
    public void checkServerTrusted(X509Certificate[] arg0, String arg1)
	throws CertificateException {
    }
    @Override
    public X509Certificate[] getAcceptedIssuers() {
	return new X509Certificate[]{};
    }};
```
###声明SSL上下文
```
try{
    //获取TLS安全协议上下文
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
