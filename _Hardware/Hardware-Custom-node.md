

IoT-LAB also provides the possibility to launch experiments on other type of nodes hosted in a gateway:
 * [Atmel SAM R21 node](Hardware-SAMR21-node) based on an Atmel SAM R21 Xplained Pro (Atmel Cortex M0).
 * [Nordic nRF52-DK](Hardware-NRF52DK-node) (Cortex M4)
 * [Nordic nRF52840-DK](Hardware-NRF5240DK-node) (Cortex M4)
 * [Nordic nRF51-DK](Hardware-NRF1DK-node) (Cortex M0+)
 * [NXP FRDM-KW41Z](Hardware-frdm-kw41z-node) (Cortex M0+)
 * [Qorvo dwm1001](Hardware-dwm1001) (Cortex M4)

### List custom nodes using cli-tools

IoT-LAB cli tools can already list and interact with custom nodes.

1. List all custom nodes available on all sites:
<pre>
experiment-cli --jmespath="items[?starts_with(@.archi, 'custom:')]" info -l
</pre>
2. List all SAM R21 nodes type available on saclay site:
<pre>
experiment-cli --jp="items[?contains(@.archi, 'samr21')]" info -l --site saclay
</pre>

### Submit an experiment on custom nodes

After choosing the nodes, submit an experiment, as you would on m3/a8 nodes.

#### On the webportal ####

Just click in the "custom" field or use "custom:..." type.

#### Cli-Tools  ####

Manual selection

<pre>
experiment-cli submit -d 60 -l saclay,custom,1-6,&lt;firmware.elf&gt;
</pre>

Property selection
<pre>
experiment-cli submit -d 60 -l 6,archi=custom:samr21:at86rf233+site=saclay,&lt;firmware.elf&gt;
</pre>

#### Access ####
The nodes serial link will then be accessible on ssh frontends with

<pre>
nc custom-&lt;id&gt;.&lt;site&gt;.iot-lab.info 20000
# or
nc custom-&lt;id&gt; 20000
</pre>

