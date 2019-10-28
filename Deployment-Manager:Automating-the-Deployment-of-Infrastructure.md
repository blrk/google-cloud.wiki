## Create a network

***
<pre>
resources:
# Create the auto-mode network
- name: mynetwork
  type: compute.v1.network
  properties:
    #RESOURCE properties go here
    autoCreateSubnetworks: true
</pre>