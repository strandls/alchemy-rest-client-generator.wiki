
# Overview

You have a set of RESTful services that drive your portal. You would like to expose these services to other applications. Writing these applications would be a lot faster and less error prone to json-format changes, uri changes etc. if one had a nice soap like client library to invoke the rest services.

A similar problem is writing tests for the rest services. Again a simple soap like client would be handy.

Hand created clients will need to maintained manually everytime you add webservices / change existing ones.

# Alchemy rest client generator
Alchemy rest client generator helps by auto generating client stubs and proxy code mimicking your webservices.

Specifically, Alchemy rest client generator
* generates a runtime proxy for a restful webservice class.
* has an ant task to generates webservice stubs and proxy implementations. This can be part of your build scripts, generating a new client every time your webservice code changes. This would constitute your client library.
* uses guice for dependency injection, leading to cleaner and more loosely coupled code
* supports query, path, matrix, header, cookie and form parameters for the rest methods

Alchemy rest client *does not*
* generate client side transfer objects as yet. Meaning if have a webservice as follows

	
		@GET
		@PATH("/history")
		public CommitInfo getHistory(String objectURI) {
			....
		}
	
	 
   the generated client will not mimic / stub the CommitInfo object. The transfer object classes / jars will need to shared with the client. This seems reasonable at the moment.


The rest client generator binaries are hosted on maven central. 

You can add the dependency as follows

Gradle 
	
	compile group: 'com.strandls.alchemy', name: 'alchemy-rest-client-generator', version: '1.0-SNAPSHOT', changing: true
	

Maven
	
	<dependency>
		<groupId>com.strandls.alchemy</groupId>
		<artifactId>alchemy-rest-client-generator</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>
	

The runtime proxy is an implementation of your webservice such that an invocation of any method on the proxy results in a REST call being made to a running instance of the webservice, for the corresponding method, with the result relayed back.

You would use a runtime proxy mostly for testing you webservice. 

For example let's consider the RESTful webservice below. The entire source can be download [attachment:restClientDemo.tgz here].

	
	package com.strandls.alchemy.restclient.demo;
	
	import javax.ws.rs.Consumes;
	import javax.ws.rs.GET;
	import javax.ws.rs.Path;
	import javax.ws.rs.PathParam;
	import javax.ws.rs.Produces;
	import javax.ws.rs.core.MediaType;
	
	import lombok.extern.slf4j.Slf4j;
	
	/**
	 * A simpleton echo service.
	 */
	@Path("/echo")
	@Slf4j
	public class EchoService {
		/**
		 * Echoes back the input string.
		 * 
		 * @param input
		 *            the input string
		 * @return the input string
		 */
		@GET
		@Path("{toEcho}")
		@Consumes(MediaType.APPLICATION_JSON)
		@Produces(MediaType.APPLICATION_JSON)
		public String echo(@PathParam("toEcho") String input) {
			log.debug("Echo service invoked with input '{}'", input);
			return input;
		}
	}
	
	

The junit test EchoServiceTest  
* starts the EchoService in a Grizzly webcontainer.
* uses the client generator to create a runtime proxy for the webservice
* tests to ensure the service works

Code relevant to using the runtime proxy is show below. 

	
	public class EchoServiceTest extends JerseyTest {
	
	        .
	        .
	        .
	
	        /**
		 * Inject the client factory.
		 */
		private AlchemyRestClientFactory clientFactory;
	
		/**
		 * Test the echo service.
		 * 
		 * @throws Exception
		 */
		@Test
		public void testEcho() throws Exception {
			EchoService echoClient = clientFactory.getInstance(EchoService.class);
			String testinput = "Hello World !!!!";
			assertEquals(testinput, echoClient.echo(testinput));
		}
	
	}
	
	
	

# Client bindings
We supply the base uri for the webservice to the generated client proxy via guice bindings. The follows Guice module is an example for how to do this.

	
	package com.strandls.alchemy.restclient.demo;
	
	import javax.ws.rs.client.Client;
	
	import com.google.inject.AbstractModule;
	import com.google.inject.Provides;
	import com.google.inject.name.Names;
	import com.strandls.alchemy.rest.client.AlchemyRestClientFactory;
	
	/**
	 * The client side guice module.
	 */
	public class ClientBindingModule extends AbstractModule {
	    /*
	     * (non-Javadoc)
	     * @see com.google.inject.AbstractModule#configure()
	     */
	    @Override
	    protected void configure() {
	        // bind the URI.
	        bind(String.class).annotatedWith(
	                Names.named(AlchemyRestClientFactory.BASE_URI_NAMED_PARAM)).toInstance("http://localhost:9999");
	        
	        // bind the client.
	        bind(Client.class).toProvider(JaxRsClientProvider.class);
	    }
	
	
	}
	

# The Jersey client provider
The proxy code uses Jersey client behind the scenes to make http calls.

The following code set's up the Jersey client. Notice the use of [JacksonJsonProvider](http://mvnrepository.com/artifact/com.fasterxml.jackson.jaxrs/jackson-jaxrs-json-provider) to transparently convert to and from json input parameters and return values.


	
	
	package com.strandls.alchemy.restclient.demo;
	
	import javax.inject.Inject;
	import javax.inject.Provider;
	import javax.inject.Singleton;
	import javax.ws.rs.client.Client;
	import javax.ws.rs.client.ClientBuilder;
	
	import lombok.RequiredArgsConstructor;
	
	import org.eclipse.net4j.util.security.ICredentialsProvider;
	import org.eclipse.net4j.util.security.IPasswordCredentials;
	import org.eclipse.net4j.util.security.PasswordCredentialsProvider;
	import org.glassfish.jersey.client.ClientConfig;
	import org.glassfish.jersey.client.filter.HttpBasicAuthFilter;
	
	import com.fasterxml.jackson.jaxrs.json.JacksonJsonProvider;
	
	/**
	 * Provides the {@link Client} after applying the jackson bindings.
	 */
	@Singleton
	@RequiredArgsConstructor(onConstructor = @_(@Inject))
	public class JaxRsClientProvider implements Provider<Client> {
	
	    /**
	     * The jackson json provider.
	     */
	    private final JacksonJsonProvider jsonProvider;
	
	    /*
	     * (non-Javadoc)
	     * @see javax.inject.Provider#get()
	     */
	    @Override
	    @Singleton
	    public Client get() {
	        final ClientConfig clientConfig = new ClientConfig();
	
	        // register the json provider
	        clientConfig.register(jsonProvider);
	
	        return ClientBuilder.newClient(clientConfig);
	    }
	}
	
	

Once you setup the client provider and a module to bind the base URI, all you need to do is inject AlchemyRestClientFactory into your code.

The rest client code generator requires the webservice classes  to be in its classpath. The generated client code however does not depend on the webservice classes.
*Note*: Client will still need in its classpath,  classes / jars for custom input paramter and return types.

Gradle example

	
	
	task generateClientSrc(dependsOn: [jar, testJar]) << {
	    ant.taskdef(name: 'restProxy', classname: 'com.strandls.alchemy.rest.client.stubgenerator.RestProxyGenerator', classpath: configurations.clientGen.asPath + ":" + jar.archivePath)
	    ant.restProxy(outputDir:"client/generated-src/main/java", includes:"com\.strandls\..*", destinationPackage:"com.strandls.alchemy.webservices.client", classSuffix:"Client")
	}
	
	


Ant example

	
	<?xml version="1.0"?>
	
	<project name="Rest Proxy Client Generation Example" default="restProxyGen"
		basedir=".">
	
		<taskdef name="restProxyGen"
			classname="com.strandls.alchemy.rest.client.stubgenerator.RestProxyGenerator"
			classpath="${task.classpath}" />
	
		<target name="restClientGen" description="Generates rest proxy clients">
			<restProxyGen outputDir="${client.src.dir}" includes=".*"
				destinationPackage="${destinationPackage}"
				classSuffix="Client" />
		</target>
	
	</project>
	
	
	

# Parameters to control client code generation
* outputDir [required] - the directory where generated code is dumped
* includes [optional] - comma separated list of regexs for webservice classes to generate clients for. Use .* to for all webservices
* excludes [optional] - comma separated list of regexs for webservice classes to exclude client generation for.
* destinationPackage [required] - the java package for generated client code
* classSuffix [optional] - Suffix if any to be added to the client class names


# Using the generated rest clients

You would need a guice module and a jersey client provider, exactly like the once shown in this section.

The following is example invocation of the auto generated client code for the echo service above.

	
	
	public class ClientApplication {
		/**
		 * Generated client
		 */
		private final EchoServiceClient echoClient;
	
		/**
		 * Create the client app
		 */
		@Inject
		public ClientApplication(EchoServiceClient echoClient) {
			this.echoClient = echoClient;
		}
	
		public String clientMethod() {
			return echoClient.echo("Hmmm... interesting rest service");
		}
	
		public static void main(String args[]) throws Exception {
			Injector injector = Guice.createInjector(new ClientGuiceModule(), // ClientGuiceModule  is auto generated
					new ClientBindingModule() // the one we coded above
					);
	
			ClientApplication application = injector
					.getInstance(ClientApplication.class);
			System.out.println(application.clientMethod());
		}
	
	}
	
	
