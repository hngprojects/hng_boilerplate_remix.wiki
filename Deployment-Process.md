### Deployment Process

#### DNS Configuration

1. **Configure DNS Records**:
   - We set up DNS records for `deployment.remixjs.boilerplate.hng.tech`, `staging.remixjs.boilerplate.hng.tech`, and `remixjs.boilerplate.hng.tech` to point to your server.

#### Accessing Deployed Projects

- **Development Environment**: Accessible at [https://deployment.remixjs.boilerplate.hng.tech](https://deployment.remixjs.boilerplate.hng.tech)
- **Staging Environment**: Accessible at [https://staging.remixjs.boilerplate.hng.tech](https://staging.remixjs.boilerplate.hng.tech)
- **Production Environment**: Accessible at [https://remixjs.boilerplate.hng.tech](https://remixjs.boilerplate.hng.tech)

#### Ensuring Uptime

The team planned for 99% uptime by utilizing a docker-compose file to spin up two containers for both the development and production environment. Except for the Staging environment, the docker-compose builds one container.  During each build, a change pushed to the main branch does not take down the server but keeps the previous running container active until the build completes. The old container is then detached, and the newly created one is used. 

NGINX is used for both load balancing and reverse proxying, ensuring that no single container becomes overwhelmed and that requests are efficiently routed to the appropriate containers. This setup helps maintain high availability and performance for the deployed projects.