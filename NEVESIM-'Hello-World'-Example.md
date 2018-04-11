This is a simple example demonstrating the usage of [[NEVESIM]].
An exponential Poisson neuron with constant firing rate is created and
the output spikes are recorded.
The resulting spike train is then plotted.

The Python program is given by:
<code>

    import pyevesim as ev
    import numpy as np
    import pylab as pl
    
    # create the network object
    net = ev.EvSimNetwork()
    
    # create a exponential Poisson neuron and add it to the network
    neuron_id = net.create( ev.ExpPoissonNeuron() )
    
    # create a recorder to record the output spike times
    recorder_id = net.record( neuron_id )
    
    # simulate the network
    net.simulate( 8.0 )
    
    # get the recorded spike times
    spike_times = net.getObject( recorder_id ).getRecordedValues()
    
    pl.figure( figsize=(8, 3) )
    pl.plot( spike_times, np.zeros(spike_times.shape[0]), '|', markersize=20 )
    pl.xlabel('time [s]')
    pl.ylabel('output spikes')
    pl.yticks([])
    pl.show()    
</code>

The resulting plot looks like this:

![Hello world](https://github.com/IGITUGraz/nevesim/blob/master/documentation/img/Ev_hello_world.png)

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


Then a exponential Poisson neuron is created and added to the network
<code>
    neuron_id = net.create(ev.ExpPoissonNeuron())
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

    pl.figure( figsize=(8, 3) )
    pl.plot( spike_times, np.zeros(spike_times.shape[0]), '|', markersize=20 )
    pl.xlabel('time [s]')
    pl.ylabel('output spikes')
    pl.yticks([])
    pl.show()    
</code>

----
other [[Examples]]
