## Create a network

***
* create a config.yaml file and add the following 
<pre>
resources:
# Create the auto-mode network
- name: mynetwork
  type: compute.v1.network
  properties:
    #RESOURCE properties go here
    autoCreateSubnetworks: true
</pre>

## Create a firewall rule

***
* In the config.yaml file add the following 
<pre>
# Create the firewall rule
- name: mynetwork-allow-http-ssh-rdp-icmp
  type: compute.v1.firewall
  properties:
    #RESOURCE properties go here   
    network: $(ref.mynetwork.selfLink)
    sourceRanges: ["0.0.0.0/0"]
    allowed:
    - IPProtocol: TCP
      ports: [22, 80, 3389]
    - IPProtocol: ICMP
</pre>

## create VM template

***
* create a file instance-template.jinja and add the following contents 
<pre>
resources:
- name: {{ env["name"] }}
  type: compute.v1.instance
  properties:
    #RESOURCE properties go here
    resources:
    - name: {{ env["name"] }}
    type: compute.v1.instance
    properties:
      machineType: zones/{{ properties["zone"] }}/machineTypes/{{ properties["machineType"] }}
      zone: {{ properties["zone"] }}
      networkInterfaces:
      - network: {{ properties["network"] }}
        subnetwork: {{ properties["subnetwork"] }}
        accessConfigs:
        - name: External NAT
          type: ONE_TO_ONE_NAT
      disks:
      - deviceName: {{ env["name"] }}
        type: PERSISTENT
        boot: true
        autoDelete: true
        initializeParams:
          sourceImage: https://www.googleapis.com/compute/v1/projects/debian-cloud/global/images/family/debian-9
</pre>

* add the following to the beginning of config.yaml to refer the instance-template.jinja file
<pre>
imports:
- path: instance-template.jinja
</pre>