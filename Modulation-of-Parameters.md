This is a simple example demonstrating the usage of [[Main_Page]].
An exponential Poisson neuron is created, the membrane
potential of which is modulated with a sine wave function.
The resulting spike train is plotted. This example is written
in Python using the pyevesim package.

<code>

    import pyevesim as ev
    import numpy as np
    import pylab as pl
    
    # set up the network
    net = ev.EvSimNetwork()
    
    neuron_id = net.create(ev.ExpPoissonNeuron())
    
    clock_id = net.create(ev.EvSimRegularClock(0.001))
    
    vm_amplitude = 2*np.sin(2*np.arange(0,8,.001))-1
    sh_amplitude = ev.SharedDblArray(vm_amplitude)
    
    modifier_id = net.create(ev.DoubleVariableModifier())
    modifier = net.getObject(modifier_id)
    modifier.setValuesArray(sh_amplitude)
    modifier.setModifiedVariable(net.getObject(neuron_id),"Vm")
    net.causalUpdateLink(modifier_id,neuron_id)
    net.connect(clock_id,0,modifier_id,0)
    
    recorder_id = net.record(neuron_id)
    
    # simulate the network
    net.simulate(8.0)
    
    # plotting results
    spike_times = net.getObject(recorder_id).getRecordedValues()
    
    pl.subplot(2,1,1)
    pl.plot(np.arange(0,8.0,0.001),vm_amplitude)
    pl.xlabel('time [s]')
    pl.ylabel('membrane potential')
    pl.subplot(2,1,2)
    pl.plot(spike_times, np.zeros(spike_times.shape[0]),'|',markersize=20)
    pl.xlabel('time [s]')
    pl.ylabel('output spikes')
    pl.yticks([])
    pl.show()
</code>

The resulting plot looks like this
![](https://github.com/IGITUGraz/nevesim/blob/master/documentation/img/Ev_field_modifiers.png)

### Line-by-line description

The example requires the [http://sim.igi.tugraz.at pyevesim],
[http://www.numpy.org NumPy] and [http://wiki.scipy.org/PyLab/ PyLab],
which can be imported using:
<code>
    import pyevesim as ev
    import numpy as np
    import pylab as pl
</code>


First a NEVESIM network is created
<code>
    net = ev.EvSimNetwork()
</code>


Then an exponential Poisson neuron is created and addded to the network
<code>
    neuron_id = net.create(ev.ExpPoissonNeuron())
</code>


A clock object is created for updating the membrane potential every
millisecond
<code>
    clock_id = net.create(ev.EvSimRegularClock(0.001))
</code>


The amplitude values are held in a shared array which is created by
<code>
    vm_amplitude = 2*np.sin(2*np.arange(0,8,.001))-1
    sh_amplitude = ev.SharedDblArray(vm_amplitude)
</code>


Next, a modifier object is added to the network that is used to update
the membrane potential. The modifier is linked to the membrane potential
field (<code>Vm</code>) of the neuron
<code>
    modifier_id = net.create(ev.DoubleVariableModifier())
    modifier = net.getObject(modifier_id)
    modifier.setValuesArray(sh_amplitude)
    modifier.setModifiedVariable(net.getObject(neuron_id),"Vm")
    net.causalUpdateLink(modifier_id,neuron_id)
    net.connect(clock_id,0,modifier_id,0)
</code>


A recorder is set up to record the output spike times
<code>
    recorder_id = net.record(neuron_id)
</code>


The network is simulated for 8 seconds
<code>
    net.simulate(8.0)
</code>


Finally, the recorded spike times are read from the recorder
<code>
    spike_times = net.getObject(recorder_id).getRecordedValues()
</code>


The results can be plotted using PyLab using the following code
<code>
    pl.subplot(2,1,1)
    pl.plot(np.arange(0,8.0,0.001),vm_amplitude)
    pl.xlabel('time [s]')
    pl.ylabel('membrane potential')
    pl.subplot(2,1,2)
    pl.plot(spike_times, np.zeros(spike_times.shape[0]),'|',markersize=20)
    pl.xlabel('time [s]')
    pl.ylabel('output spikes')
    pl.yticks([])
    pl.show()
</code>

----
other [[Examples]]

