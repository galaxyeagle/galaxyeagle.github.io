---
layout : page
title: LASER
date : 2026-12-15
---
<style>
  html {
    background: #ffffff no-repeat center center fixed;
    background-size: cover;
  }
  #bg-image {
    display: none; /* Hide video on this page */
  }
  .body-css {
    color: black; /* Set default text color for body for this page only */
  }
  a { color: blue; }
  a:hover { color: red; }

  pre, code {
      color: #FF0099;
  }

</style>


## Introduction

Light is produced by several physical processes, but not all light is created equal. A conventional bulb, an LED and a laser may all emit electromagnetic radiation, yet the underlying mechanisms and properties of their light differ considerably. Understanding these differences begins with how atoms interact with energy.

## Atomic Energy States and the Production of Light

Electrons in atoms occupy discrete energy states. The lowest is called the ground state, while higher-energy states are called excited states. When an atom absorbs energy, an electron can transition to a higher energy level.

This energy can be supplied through electrical excitation, heat, collisions with other particles or absorption of electromagnetic radiation. An external voltage is therefore a common means of excitation, but not a fundamental requirement.

Excited states are generally unstable. When an electron transitions to a lower energy state, the atom releases the excess energy as a photon, a discrete packet of electromagnetic energy.

The energy of the photon is determined by the difference between the two energy levels:

$$
E=hf
$$

Here, $$E$$ is photon energy, $$h$$ is Planck's constant and $$f$$ is frequency. This explains why different atomic transitions can produce different wavelengths and colours of light.

## Spontaneous and Stimulated Emission

There are two fundamental ways an excited atom can release a photon.

In spontaneous emission, an excited atom independently and probabilistically transitions to a lower energy state, releasing a photon. Its exact emission time is unpredictable, and the emitted radiation has no fixed phase relationship with photons emitted independently by other atoms.

This is the principal emission mechanism in many conventional light sources. Incandescent bulbs produce light through thermal radiation, while fluorescent lamps and LEDs employ different excitation and emission mechanisms.

Stimulated emission, however, is fundamentally different. The process was theoretically described by Albert Einstein in 1917.

When a photon of the appropriate energy interacts with an excited atom, it can stimulate the atom to transition to a lower energy state and release another photon. The emitted photon joins the same optical mode as the stimulating radiation, sharing its frequency, direction and polarization, with a definite phase relationship.

Instead of producing independent radiation, stimulated emission reinforces an existing electromagnetic field. This is the fundamental principle behind lasers.

## What Makes a Laser Different from a Lightbulb?

Both a conventional light source and a laser require external energy. The distinction is not the presence of an energy source but how that energy is used.

Under ordinary conditions, most atoms occupy lower energy states. Consequently, incoming photons are more likely to be absorbed than to stimulate additional emission.

For laser operation, we need to establish a condition called **population inversion**, in which more particles occupy the upper lasing energy level than the lower one.

This non-equilibrium condition is achieved by supplying energy to a material called the gain medium or active medium. The process is known as pumping.

Depending on the laser, pumping may occur through electrical current, optical excitation or particle collisions. Semiconductor lasers, for example, use electrical current across a specially designed semiconductor junction, while gas lasers can use electrical discharges.

## Metastable States and Three-Level versus Four-Level Lasers

Not all excited states have the same lifetime. Some decay rapidly, while others persist considerably longer. These relatively long-lived states are called metastable states.

They are particularly useful in lasers because they allow excited particles to accumulate, making population inversion possible.

In a three-level laser, particles are pumped from the ground state to a higher energy state and subsequently transition into a metastable upper lasing state. Laser emission then occurs when they return to the ground state. A major limitation is that the lower lasing level is the ground state itself, making population inversion relatively difficult.

In a four-level laser, the lower lasing state is an excited state that rapidly empties into the ground state. This prevents particles from accumulating at the lower lasing level, making population inversion easier and generally improving efficiency.

## Where Does the First Photon in a Laser Come From?

An interesting question arises once population inversion has been established: where does the initial photon required for stimulated emission originate?

It does not require another external laser.

Spontaneous emission is already occurring within the excited gain medium. Some excited particles naturally release photons, which can act as initial seeds for laser amplification.

Most of these photons travel in random directions and escape. However, photons travelling along the axis of the optical resonator can undergo repeated reflections between its mirrors.

As they pass through the gain medium, they stimulate further emission. The resulting photons reinforce the existing optical field, producing amplification.

Thus, spontaneous emission provides the initial seed, while stimulated emission produces the amplification responsible for laser action.

## The Optical Resonator: Organising and Amplifying Light

A typical laser contains an optical resonator consisting of two mirrors positioned around the gain medium. One mirror is highly reflective, while the other is partially transparent.

Photons travelling along the resonator axis reflect repeatedly between the mirrors, passing through the gain medium and stimulating additional emission.

The resonator provides optical feedback and favours particular electromagnetic modes. Radiation that does not travel in the supported modes generally escapes without undergoing the same repeated amplification.

As amplification builds up, a fraction of the light passes through the partially transparent mirror, emerging as the laser beam.

The resonator does not convert every spontaneously emitted photon into coherent light. Rather, it selectively amplifies particular optical modes through repeated interaction with the gain medium.

## Why Is Laser Light So Special?

Laser light has three particularly important characteristics.

**Coherence** refers to the correlation between the phases of electromagnetic waves. Stimulated emission and the resonator establish a strong phase relationship in the amplified optical field. This makes lasers useful in interferometry, holography and precision measurement.

**Spectral purity** refers to the concentration of emitted light around a narrow range of wavelengths. Lasers are often described as monochromatic, although real lasers have a finite spectral linewidth.

**Directionality** refers to the relatively small divergence of a laser beam compared with ordinary light sources. Laser beams are not perfectly parallel, but their divergence can be extremely small.

Together, these properties make lasers valuable in applications requiring precision, measurement and controlled energy delivery.

## Continuous-Wave and Pulsed Lasers

Lasers can operate in two broad ways: continuous-wave (CW) operation and pulsed operation.

A continuous-wave laser produces relatively steady optical output. This is useful when energy must be delivered continuously, such as in certain surgical procedures and industrial cutting applications. Carbon-dioxide lasers, for example, are used for cutting tissue and other materials.

Pulsed lasers, in contrast, release energy in short bursts. Their advantage is the ability to deliver substantial energy over extremely short durations.

Peak power is approximately:

$$
P_{\text{peak}}=\frac{E_{\text{pulse}}}{\Delta t}
$$

Here, $$E_{\text{pulse}}$$ is the energy in a pulse and \(\Delta t\) is its duration.

A shorter pulse can therefore produce much higher peak power without requiring the laser to sustain that power continuously.

This is useful in applications requiring precise material interaction, limited thermal diffusion or the study of extremely rapid physical processes. Pulsed lasers are used in certain ophthalmological procedures, kidney-stone fragmentation and ultrafast spectroscopy.

The choice between continuous and pulsed operation depends on the desired physical effect, not simply on the laser material.

## How Are Laser Pulses Generated?

Two important techniques are Q-switching and mode-locking.

In Q-switching, energy is initially accumulated in the gain medium while the resonator is prevented from sustaining strong laser oscillation. When the cavity is switched to a high-Q condition, the stored energy is released rapidly as an intense pulse.

Mode-locking works differently. It establishes fixed phase relationships between different longitudinal modes of the optical resonator. Their constructive interference produces extremely short pulses, sometimes lasting only femtoseconds $$(10^{-15}$$ seconds).

These ultrashort pulses allow scientists to investigate chemical reactions and other processes occurring on incredibly short timescales.

## Different Laser Media

The active medium influences a laser's wavelength, energy-level structure, efficiency and operating characteristics.

Gas lasers use gases or gas mixtures. Carbon-dioxide lasers are widely used in industrial applications, while helium-neon lasers produce familiar red light.

Solid-state lasers use crystals or glasses containing active ions. Nd:YAG, which uses neodymium-doped yttrium aluminium garnet, is a prominent example.

Semiconductor lasers use specially engineered semiconductor junctions. They are compact, efficient and easily integrated into electronic systems, making them essential in optical communication, barcode scanners, laser printers and optical storage.

Whether a laser operates continuously or in pulses depends not only on its active medium but also on its cavity design, pumping conditions and operating techniques.

## LiDAR: Measuring Distance with Light

One of the most interesting applications of lasers is LiDAR, or Light Detection and Ranging.

LiDAR works on the time-of-flight principle. A system transmits a short laser pulse towards an object and measures the time taken for the reflected light to return.

Since the speed of light is known, distance can be calculated:

$$
d=\frac{ct}{2}
$$

Here, $$d$$ is the distance, $$c$$ is the speed of light and $$t$$ is the total round-trip travel time. Division by two accounts for the outgoing and returning journeys.

The use of short pulses allows the system to distinguish individual measurements and calculate distances accurately.

By scanning multiple directions, LiDAR systems can generate detailed three-dimensional representations of their surroundings. Applications include autonomous navigation, robotics, surveying, archaeological exploration and environmental monitoring.

LiDAR can even reveal ancient structures beneath dense forest canopies by mapping the underlying terrain through gaps in vegetation. Laser ranging is also used in planetary science, including measurements of the Earth-Moon distance through lunar laser ranging experiments.

## Laser Guidance: Using Reflected Light as a Reference

Lasers also provide the basis for certain precision-guidance systems.

In semi-active laser guidance, an external source illuminates a target with laser energy. A seeker on the guided object detects the laser light reflected from that target and uses it as a reference for determining its direction.

The guided object does not necessarily generate the laser beam itself.

This is different from LiDAR, which primarily measures distance through the time taken for reflected pulses to return. Semi-active laser guidance instead uses reflected laser energy to identify and track an illuminated target.

Another concept is beam-riding guidance, in which a system uses a laser beam as a reference for maintaining its trajectory.

These applications demonstrate how the directionality and controllability of laser radiation can provide precise optical references.

## Medical Applications: Controlling Energy at the Scale of Tissue

Laser technology has transformed several medical procedures because it allows energy to be delivered to specific regions of biological tissue.

Different wavelengths interact differently with tissue components. Some are strongly absorbed by water, others by haemoglobin or melanin, while certain wavelengths penetrate more deeply.

Excimer lasers are used in ophthalmology to reshape the cornea through controlled tissue removal. Carbon-dioxide lasers are used for surgical cutting because their energy is strongly absorbed by water-containing tissue. Pulsed lasers are also employed in applications such as kidney-stone fragmentation and the treatment of certain vascular and dermatological conditions.

The choice of wavelength, pulse duration and energy determines the biological effect. Laser surgery is therefore not a single technique but a collection of applications based on the interaction between electromagnetic radiation and biological matter.

## From Atomic Physics to Engineering

Laser technology connects several fundamental concepts across physics and engineering.

At the atomic level, quantised energy states explain how matter absorbs and releases energy. Spontaneous and stimulated emission describe two different mechanisms of photon production. Pumping and population inversion establish the conditions for optical amplification, while the resonant cavity provides the feedback needed to sustain it.

The resulting properties—coherence, spectral purity and directionality—make lasers useful for applications ranging from optical communication and medical surgery to LiDAR, precision measurement and industrial manufacturing.

Perhaps the most remarkable aspect of laser technology is that it takes the natural interaction between light and matter and uses carefully engineered conditions to amplify and organise electromagnetic radiation.

It is a compelling demonstration of how understanding fundamental physics allows us to develop technologies that measure, manipulate and interact with the world with extraordinary precision.
