The difficulty is that we have a two level run of chef : one that is embedded, and one that is the regular (optional) chef run)

Idea: generate a json file that is used by everything
1/ directly by hdeploy
2/ by embedded chef to configure things behind it

The 2/ should be pretty basic

We can support multiple APIs but only serve one. Always only serve one: the default one

['hdeploy']['api']['default'] = {

  // used by client (and for now, by server)
  user: 'username',
  pass: 'password',

  // used by server and client
  url: 'http(s)://something/'

  // only for server
  server: {
    cassandra: {
      // cassandra stuff
    }
  }
}

What does the server need?
Different directory
The API params

So I can make it a separate config for the server - that is copied (deep copied?) as we activate the hdeploy
IF (and only if! I have an activation for the client : install client package
IF (and only if! I have an activate for the serve : install server package

for the server, have an 'embedded cassandra' option that will download the package.
This will allow simple configuration


one is API that mostly specifies a name (default), an URL, and client access (user, pass)
one is API_serve that specifies active: true (will do more later)


For client/build
They need the api default

LWRPS:

hdeploy_deploy "app:env" do
  api (defaults to 'default')
  current
  etc
  active true
end

// we really only support one client
hdeploy_client "default" do
  // does some tuning for the client
end

The criteria to activate the client is if there is at least one deploy to true
No deactivation - just a silent stop


hdeploy_build "app" do
  api (defaults to 'default')
  repository default.
end

hdeploy_repository "default" do
  file or other.
end


