This example demonstrates the usage of synapses, spike responses and Poisson neurons in NEVESIM.
A feed-forward network with 20 input neurons and one output neuron is generated. The network is
simulated letting the input neurons fire with 1Hz Poisson rate. The resulting membrane potential
and spike train of the output neuron are plotted. This example is written
in Python using the [http://sim.igi.tugraz.at pyevesim] package.
The example requires the [http://sim.igi.tugraz.at pyevesim],
[http://www.numpy.org NumPy] and [http://wiki.scipy.org/PyLab/ PyLab] for plotting the results,
which are imported into namespaces <code>ev</code>, <code>np</code> and <code>pl</code>,
respectively.
Only the most important commands are discussed here, the full source code can be downloaded here:
[[https://github.com/IGITUGraz/nevesim]].

### Code Description

First a [http://sim.igi.tugraz.at/nevesim/docu/classNeurSamplingNetwork.html NeurSamplingNetwork]
is created, which provides more advanced methods for connecting neurons than the
basic [http://sim.igi.tugraz.at/nevesim/docu/classEvSimNetwork.html EvSimNetwork] class.
In addition one output and 20 input neurons are created.

<code>
     
     net = ev.NeurSamplingNetwork()
     in_nrn_ids = net.create(ev.PLExpPoissonNeuron(1, 1.0, 0.0), 20)
     outp_nrn_id = net.create(ev.PLExpPoissonNeuron(50, -3, 0.0), 1)
</code>

The base rate of the input neurons is set to 1Hz. The base rate of
the output neuron is set to 50Hz and the bias is set to -3 which
gives a (soft) firing threshold at 3.


Next a double exponential spike response is created. Here the general
class [http://sim.igi.tugraz.at/nevesim/docu/classPLAdditiveKernelSpikeResponse.html PLAdditiveKernelSpikeResponse]
is used which takes a list of PSP amplitudes and a list of time points.
The PSP values between the time points are linearly interpolated. We
use here 15 interpolation points

<code>

    alpha_rise = 0.002
    alpha_fall = 0.020
    time_points = np.array( [.000, .002, .004, .005, .006, .008, .012, .018,
                             .030, .040, .050, .070, .090, .125, .175] )
    amp_values = v.SharedDblArray( np.exp(-(time_points[:-1])/alpha_fall)
                                  -np.exp(-(time_points[:-1])/alpha_rise) )
    time_steps = ev.SharedDblArray(np.diff(time_points))
    sr_proto = ev.PLAdditiveKernelSpikeResponse(amp_values, time_steps)
</code>


The input neurons can then be connected to the output neuron using:
<code>
    syn_proto = ev.CompositeSynapse(ev.PLBasicActiveSynapse(2), sr_proto)
    syn_id = net.connectAll2All(in_nrn_ids, outp_nrn_id, syn_proto)
</code>

here the synapse type
[http://sim.igi.tugraz.at/nevesim/docu/classPLBasicActiveSynapse.html PLBasicActiveSynapse]
was used, with synaptic weights set to 2.


After mounting recorders to this network and simulating it for 1 second
we get this result

![](https://github.com/IGITUGraz/nevesim/blob/master/documentation/img/Ev_additive_spike_response.png)

----
other [[Examples]]

