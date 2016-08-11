

IoT-LAB also provides the possibility to launch experiments on other type of nodes hosted in a gateway. 

For the moment, custom nodes are available in [Saclay site](https://www.iot-lab.info/deployment/saclay/):
 * [Atmel SAM R21 node](Hardware-SAMR21-node) based on an Atmel SAM R21 Xplained Pro (Atmel Cortex M0).

## Examples of commands to list custom nodes

IoT-LAB cli tools already provides way to list and interact with custom nodes.

1. List all custom nodes available on all sites:
<pre>
experiment-cli --jmespath="items[?starts_with(@.archi, 'custom:')]" info -l
</pre>
2. List all custom nodes available on saclay site:
<pre>
experiment-cli --jmespath="items[?starts_with(@.archi, 'custom:')]" info -l --site saclay
</pre>
3. List all SAM R21 nodes type available on saclay site:
<pre>
experiment-cli --jmespath="items[?starts_with(@.archi, 'custom:samr21')]" info -l --site saclay
</pre>
