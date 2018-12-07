# List of features in the miniservice template

<table>
	<thead>
		<th>No.</th>
    	<th>Feature</th>
		<th>Type of feature</th>
    	<th>Description</th>
		<th>Guidance</th>
  	</thead>
  	<tbody>
 		<tr>
      		<td align="center">1.</td>
      		<td>EfCore or MongoDb</td>
			<td>Opt-in</td>
			<td>Database Providers: Entity Framework(SQL Server, MySQL, and SQLite) and MongoDb</td>
		<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-data-providers">link</a></td>
     	</tr>
		<tr>
      		<td align="center">2.</td>
      		<td>RestClient</td>
			<td>Out of the box</td>
			<td>The Rest client along with failure resilient mechanism which uses to call to another endpoints</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-restclient">link</a></td>
     	</tr>
		<tr>
      		<td align="center">3.</td>
      		<td>DomainEventBus</td>
			<td>Out of the box</td>
			<td>In-memory domain event bus which allows another subscribers to subscribe and publish other events to distributed bus.</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-domain-event-bus">link</a></td>
     	</tr>
		<tr>
      		<td align="center">4.</td>
      		<td>CleanArch</td>
			<td>Opt-in</td>
			<td>Build-in with simplify Clean Architecture elements which help developers easy to organize the code with clean style</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-clean-architecture">link</a></td>
     	</tr>
		<tr>
      		<td align="center">5.</td>
      		<td>Cache</td>
			<td>Out of the box</td>
			<td>Output cache for WebAPI</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-cache">link</a></td>
     	</tr>
		<tr>
      		<td align="center">6.</td>
      		<td>ApiVersion</td>
			<td>Opt-in</td>
			<td>Help to organize the API along with versioning its</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-api-version">link</a></td>
     	</tr>
		<tr>
      		<td align="center">7.</td>
      		<td>Mvc</td>
			<td>Out of the box</td>
			<td>Add Mvc code style for WebAPI</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-mvc">link</a></td>
     	</tr>
		<tr>
      		<td align="center">8.</td>
      		<td>DetailException</td>
			<td>Out of the box</td>
			<td>Exception handling with details of stack trace in clean structure which helps a lot in debug and error trace</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-detail-exception">link</a></td>
     	</tr>
		<tr>
      		<td align="center">9.</td>
      		<td>AuthN</td>
			<td>Opt-in</td>
			<td>Enabled ability which helps to do authentication on the API with the effortless works</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-authn">link</a></td>
     	</tr>
		<tr>
      		<td align="center">10.</td>
      		<td>OpenApi</td>
			<td>Opt-in</td>
			<td>Support the OpenApi standard with the Swagger file generated out of the box.</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-open-api">link</a></td>
     	</tr>
		<tr>
      		<td align="center">11.</td>
      		<td>Cors</td>
			<td>Out of the box</td>
			<td>Support CORS mechanism then we can configure the white list of accessing sites.</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-cors">link</a></td>
     	</tr>
		<tr>
      		<td align="center">12.</td>
      		<td>HeaderForward</td>
			<td>Out of the box</td>
			<td>Help to forward x-forward-for and x-forward-proto headers in case we host behind of the reverse proxy or load balancer</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-header-forward">link</a></td>
     	</tr>
		<tr>
      		<td align="center">13.</td>
      		<td>OpenApi-Profiler</td>
			<td>Opt-in</td>
			<td>Enable the profiler for WebAPI which is we can see how many seconds does it take to do the request to the WebAPI</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-open-api-profiler">link</a></td>
     	</tr>
		<tr>
      		<td align="center">14.</td>
      		<td>Health</td>
			<td>Out of the box</td>
			<td>Expose <b>/healthz</b> endpoint so that the orchestrator like Docker Swarm or Kubernetes can check that to make sure the readiness of the application</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-health">link</a></td>
     	</tr>
		<tr>
      		<td align="center">15.</td>
      		<td>HealthUI</td>
			<td>Opt-in</td>
			<td>Look and feel for health check the endpoint with the fancy UI</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-health-ui">link</a></td>
     	</tr>
  	</tbody>
</table>

# Additional features 

<table>
	<thead>
		<th>No.</th>
    	<th>Feature</th>
		<th>Type of feature</th>
    	<th>Description</th>
		<th>Guidance</th>
  	</thead>
  	<tbody>
 		<tr>
      		<td align="center">1.</td>
      		<td>In-Process Bus</td>
			<td>Opt-in</td>
			<td>Help to publish and subscribe the domain events in simplify cases</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-in-process-bus">link</a></td>
     	</tr>
		<tr>
      		<td align="center">2.</td>
      		<td>Redis Bus</td>
			<td>Opt-in</td>
			<td>Help to publish and subscribe the domain events in high scalability style using Redis Broker</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-redis-bus">link</a></td>
     	</tr>
		<tr>
      		<td align="center">3.</td>
      		<td>Kafka Bus</td>
			<td>Opt-in</td>
			<td>Help to publish and subscribe the domain events in high scalability style using Kafka Broker</td>
			<td><a href="https://github.com/cloudnative-netcore/netcorekit/wiki/features-redis-bus">link</a></td>
     	</tr>
  	</tbody>
</table>