![Audinux](../images/AudinuxBanner.png)

## News

Build for Fedora 45 is currently running.

Since Fedora 35, the repository is called Audinux (due to a conflict with the website linuxmao.org).

I will stop building the RT kernel 5.15 because it has too many problems with audio (the USB Audio driver seems to have a lot of problems and doesn't play well with pipewire).
I will stop building the RT kernel 5.10 because it has a build problem with the last version of gcc..
I will stop building the RT kernel 6.6 because it is now included in the default Fedora kernel (needs boot options to be activated)

Kernel-rt is back and now, the NVidia driver compiles fine with this kernel !

### Interesting packages for 2026
  * neuralblender
  
    <https://sourceforge.net/projects/neuralblender>

    Guitar amp modeling plugin based on RTNeural and NeuralAmp.
	
    <img src="images/neuralblender.png" alt="NeuralBlender screenshot" style="max-width: 50%;">
  
  * rusty-amp
  
    <https://github.com/danylokravchenko/rusty-amp>
  
    Guitar rig in your terminal with external plugins support.
  
    <img src="images/rusty-amp.png" alt="Rusty Amp screenshot" style="max-width: 50%;">
  
  * zestbay

    <https://github.com/lemonxah/zestbay>

    A PipeWire patchbay for Linux that visualizes your audio graph, hosts LV2 effects plugins inline, and auto-connects ports with persistent routing rules.
	
    <img src="images/zestbay.png" alt="ZestBay screenshot" style="max-width: 50%;">
  
  * spectrumworx

    <https://github.com/surge-synthesizer/SpectrumWorx>
	
	A port of Little Endian's SpectrumWorx effect plugin to modern plugin standards.
	
    <img src="images/spectrumworx.png" alt="SpectrumWorx screenshot" style="max-width: 50%;">
  
  * audio-topology-profile
  
    CPU topology aware audio tuning for PipeWire/JACK.
	
  * nodebox
  
    <https://nodebox.net>
	
	Node-based GUI for data visualizations and generative design.

    <img src="images/nodebox.png" alt="SmoothIR screenshot" style="max-width: 50%;">	

  * nextstudio
  
    <https://github.com/BaraMGB/NextStudio>
	
	Digital Audio Workstation built with JUCE and Tracktion Engine.

    <img src="images/nextstudio.png" alt="SmoothIR screenshot" style="max-width: 50%;">	

  * smoothir
  
    <https://github.com/brummer10/SmoothIR>
	
	Creating impulse responses (IRs) through spectral matching of two audio files.

    <img src="images/smoothir.png" alt="SmoothIR screenshot" style="max-width: 50%;">	

  * kernel-audio-tuned
  
    Audio tuned kernel boot entries for Fedora.
	
  * luma
  
    <https://github.com/brummer10/Luma>
	
	Luma is a lightweight, multi-instance LV2 host for Linux.
	
    <img src="images/luma.png" alt="Luma screenshot" style="max-width: 50%;">	
	
  * protoplug
  
    <https://github.com/pac-dev/protoplug>
	
	Create audio plugins on-the-fly with Lua.
	
    <img src="images/protoplug.png" alt="Protoplug screenshot" style="max-width: 50%;">	
	
  * pluginval
  
    <https://github.com/Tracktion/pluginval>
	
    Cross platform plugin testing and validation tool.
	
  * audiveris
  
    <https://github.com/Audiveris/audiveris>
	
	Latest generation of Audiveris OMR engine.
	
  * maolan
  
    <https://github.com/maolan/maolan>
	
	Maolan is a Rust DAW focused on recording, editing, routing, automation, export, and plugin hosting.
	
    <img src="images/maolan.gif" alt="Maolan screenshot" style="max-width: 50%;">	
	
  * yadaw
  
    <https://github.com/mlm-games/yadaw>
	
	An sfx creation tool and midi player that doesn't crash often.
	
    <img src="images/yadaw.gif" alt="YaDAW screenshot" style="max-width: 50%;">	
	
  * magda-core
  
    <https://github.com/Conceptual-Machines/magda-core>
	
    A DAW built for automation, transformation, and fast musical iteration.
	
    <img src="images/magda-core.png" alt="Magda-core screenshot" style="max-width: 50%;">	
	
  * guitarmidi
  
    <https://github.com/geraldmwangi/GuitarMidi-LV2>
	
    A concept for guitar to midi as an lv2 plugin.
	
    <img src="images/guitarmidi.png" alt="Guitarmidi screenshot" style="max-width: 50%;">	

  * vimix
  
    <https://github.com/brunoherbelin/vimix>
	
    A live video mixer.
	
    <img src="images/vimix.png" alt="ViMIX screenshot" style="max-width: 50%;">	

  * rustortion
  
    <https://github.com/OpenSauce/rustortion>
	
    A low latency guitar amp simulator.
	
    <img src="images/rustortion.png" alt="Rustortion screenshot" style="max-width: 50%;">	

  * infinite
  
    <https://n1m21n.github.io/Infinite>
	
    Infinite is a node-based audiovisual workstation — real-time GPU video compositing, procedural 3D geometry, modular synths, DSP, and VST3 plugin hosting.
	
    <img src="images/infinite.png" alt="Infinite screenshot" style="max-width: 50%;">	

  * hydra-rust
  
    <https://github.com/sova-org/hydra-rust>
	
    Prototype of hydra remade in Rust. A great tool for audio reactive video.
	
    <img src="images/hydra.png" alt="Hydra-rust screenshot" style="max-width: 50%;">	

  * bytebeat
  
    <https://github.com/ycollet/ByteBeat>
	
    Bytebeat player in Rust with a collection of many formulas from around the internet.
	
    <img src="images/bytebeat.png" alt="ByteBeat screenshot" style="max-width: 50%;">	

  * ibniz-rust
  
    <https://github.com/ycollet/IBNIZ-rust>
	
    A clone of the old IBNIZ VM in Rust.
	
    <img src="images/ibniz-rust.png" alt="IBNIZ-rust screenshot" style="max-width: 50%;">	

  * tone3000
  
    <https://github.com/tone-3000/tone3000-plugin>
	
    TONE3000 plugin (a NAM loader).
	
    <img src="images/tone3000.png" alt="Tone3000 plugin screenshot" style="max-width: 50%;">	

  * frippertron
  
    <https://github.com/elgaucholoco/Frippertron>
	
    An audio vst plugin simulating a frippertronic installation.
	
    <img src="images/frippertron.png" alt="frippertron plugin screenshot" style="max-width: 50%;">	

  * faderframe
  
    <https://github.com/BurningTreeC/faderframe>
	
    A DAW for Linux.
	
    <img src="images/faderframe.png" alt="fadderframe screenshot" style="max-width: 50%;">	

  * soundcraft
  
    <https://github.com/storytold/soundcraft>
	
    An open-source, clean-room reimplementation of Avid Pro Tools in pure Rust.
	
    <img src="images/soundcraft.png" alt="soundcraft screenshot" style="max-width: 50%;">	

  * CA-72
  
    <https://github.com/idlefoundry/ca-72>
	
    A synthesizer plug-in modelled from the circuit of a 1970s analogue synthesizer.
	
    <img src="images/ca-72.png" alt="ca-72 plugin screenshot" style="max-width: 50%;">	

  * open-riff-box
  
    <https://github.com/dlujic/open-riff-box>
	
    Free, open-source, lightweight guitar effects processor.
	
    <img src="images/open_riff_box.png" alt="open-riff-box screenshot" style="max-width: 50%;">	

  * atomik-rack
  
    <https://github.com/atomikfactory/atomik-rack>
	
    A modular DAW written in Rust
	
    <img src="images/atomik-rack.png" alt="atomik-rack screenshot" style="max-width: 50%;">	

  * boucle-en-scene
  
    <https://boucle-en-scene.fr>
	
    A MIDI and audio loop launcher, for live performance or practice
	
    <img src="images/boucle-en-scene.png" alt="boucle-en-scene screenshot" style="max-width: 50%;">	

  * grm_guitar
  
    <https://github.com/innermost47/grm-guitar-vst>
	
    A physically modelled acoustic guitar as a free VST3 / standalone plugin: every string, pick, palm, finger, body and room is a GRM network solved in C++, with a guitar roll that writes notes string by string
	
    <img src="images/grm-guitar.png" alt="grm_guitar screenshot" style="max-width: 50%;">	

  * kabesalat
  
    <https://github.com/ssalentin/kabelsalat>
	
    Live audio/MIDI wiring, alive — an AUM-style plugin host for Linux with animated cables
	
    <img src="images/kabelsalat.png" alt="kabelsalat screenshot" style="max-width: 50%;">	

  * lynx-share
  
    <https://github.com/Ka1-S/LYNX-SHARE>
	
    Lightweight open-source DAW with the FL Studio workflow: Channel Rack, Piano Roll, Playlist, Mixer and .flp import
	
    <img src="images/lynx-share.png" alt="lynx-share screenshot" style="max-width: 50%;">	

  * qjams
  
    <https://github.com/robw-nl/QJams>
	
    Musician 12-track audio&video recording&jam DAW
	
    <img src="images/qjams.png" alt="qjams screenshot" style="max-width: 50%;">	

### News for november 2026
* new packages
  * ansiedad-rust 0.0.1-3
  * atomik-rack 0.5.0-1
  * boucle-en-scene 0.6-4
  * grm_guitar 0.4.1-1
  * kabelsalat 0.4.0-1
  * lynx-share 0.1.32-2
  * qjams 1.0.2-1
  * sstv-rust 1.2.0-1
  
* updated packages
  * BespokeSynth-weekly 1.3.10-46
  * JUCE 9.0.6-10
  * JUCE7 7.0.14-11
  * JUCE8 8.0.17-10
  * LMTR 0.4.6-1
  * a2core 0.4.0-2
  * airwin2rack 1:1.0.0-1
  * airwindows 0.0.1-123
  * ams-lv2 1.2.2-4
  * amsynth-mao 2.0.1-1
  * boreas 0.2.0-1
  * bytebeat 1.3.0-2
  * ca-72 0.3.2-1
  * cagire 0.2.7-1
  * cetone-synth 1.1.0-1
  * cetone-synth-light 1.2.0-1
  * cetone033-synth 1.1.0-1
  * chataigne 1.10.5-1
  * chuck 1.5.5.9-3
  * classicreverb-re02 1.2.0-1
  * classicreverb-re03 1.2.0-1
  * classicreverb-re04 1.2.1-1
  * cmajor 1.0.3314-1
  * dexed 1.1.1-4
  * drumlabooh 14.2.0-2
  * drumrox-kits 7.0.1-7
  * faderframe 0.47.0-1
  * fasttracker2 2.30-3
  * faustlive 2.5.22-2
  * firefly-synth-2 2.1.7-1
  * floe 2.0.8-2
  * fluida 0.9.6-1
  * fmit 1.4.7-1
  * fsvr 0.8.5-1
  * gearmulator 2.2.28-1
  * geonkick 3.9.1-2
  * hydra-rust 0.0.1-28
  * ibniz-rust 1.0.5-1
  * infinite 2.1.0-4
  * jamulus 3.12.6-8
  * jc303 0.14.1-3
  * kholorsstation 1.29.0-1
  * kmidimon 1.4.2-1
  * leiningen 2.13.1-1
  * lesynth-fourier 1.5.0-1
  * libdiginet 0.1.9-1
  * libmackie 0.1.2-1
  * libreac 1.10.0-1
  * libsurface 0.2.3-1
  * lmms-mao-weekly 1.2.99-58
  * lsp-plugins 1.2.37-1
  * luna-co-software 0.0.1-17
  * luppolo 1:0.3.1-1
  * mango 0.2.1-1
  * maolan 0.4.2-1
  * maolan-plugins 0.1.4-1
  * minaton-xt 1.2.0-1
  * miniaudicle 1.5.5.9-3
  * ml7 0.6.1-1
  * mod-host 0.10.6.f14a230-14
  * mtrak 0.9.0-1
  * mx44-rust 1.0.1-1
  * nebula-de-esser 3.4.0-1
  * nodebox 3.2.0-2
  * noise-repellent 0.4.2-6
  * non-mixer-xt 2.0.17-4
  * noteahead 13.0.0-1
  * omx-contract 3.9.1-1
  * openwurli 0.9.1-1
  * padthv1 1.5.2-4
  * polyphone 2.7.3-4
  * processing 4.5.8-3
  * protracker2 1.94-4
  * python-leggio 0.4.4-1
  * qlcplus 5.3.1-1
  * qpitch 2.1-1
  * qtractor-mao 1.7.0-2
  * qutecsound 7.4.8-3
  * rack-v2-APLab-UTILITY 2.0.0-2
  * rack-v2-Aluminium 2.3.2-2
  * rack-v2-AmbientModules 2.5.3-2
  * rack-v2-AmetistaWaves 2.0.0-2
  * rack-v2-Animatek 2.5.11-2
  * rack-v2-ArhythmeticUnits-Fourier 2.3.0-2
  * rack-v2-Autodafe 2.0.6-2
  * rack-v2-BCNmodular 2.4.0-2
  * rack-v2-BasicHumanTastes 2.0.1-2
  * rack-v2-Bidoo 2.7.13-2
  * rack-v2-Bruer 2.0.4-2
  * rack-v2-CVfunk 2.0.55-2
  * rack-v2-ChooChoo 2.0.4-2
  * rack-v2-ChordChemist 2.0.4-2
  * rack-v2-Coal_Dynamics 2.8.3-2
  * rack-v2-ComingInSecond 2.4.0-2
  * rack-v2-DanTSynth 2.0.3-2
  * rack-v2-Dead-Air 2.0.1-2
  * rack-v2-DreamerDevelopment 2.1.3-2
  * rack-v2-DreamerHelp 2.1.2-2
  * rack-v2-FightingPint 2.0.2-2
  * rack-v2-FilthAssembly 2.2.1-2
  * rack-v2-Fourfold 2.7.1-2
  * rack-v2-HemiolaAudio 2.1.0-2
  * rack-v2-HolonicSystems-Free 2.0.9-2
  * rack-v2-JW-Modules 2.0.46-2
  * rack-v2-Jezric 2.0.0-2
  * rack-v2-KansuAudio 2.0.2-2
  * rack-v2-LOGinstruments 2.0.6-2
  * rack-v2-Leviathan 2.14.1-2
  * rack-v2-Liminal_Intent 2.1.0-2
  * rack-v2-LjomiSystems 2.1.0-2
  * rack-v2-Moffenzeef 2.7.1-2
  * rack-v2-Nauta 2.0.0-2
  * rack-v2-NegativeDamage 2.4.0-2
  * rack-v2-OV 2.0.4-2
  * rack-v2-PaxBonkers 2.5.0-2
  * rack-v2-PlanBStudio 2.3.0-2
  * rack-v2-RareBreeds_Orbits 2.1.0-2
  * rack-v2-RobotBoy 2.5.1-2
  * rack-v2-STJ 2.13.2-2
  * rack-v2-SignalFunctionSet 2.27.1-2
  * rack-v2-SilenceTouch 2.1.2-2
  * rack-v2-Sparrows 2.2.0-2
  * rack-v2-StochasticTelegraph 2.0.30-2
  * rack-v2-SynTHBloK 2.2.0-2
  * rack-v2-TJBAudio 2.1.0-2
  * rack-v2-Tessera 2.1.1-2
  * rack-v2-Vulcanometry 2.1.0-2
  * rack-v2-W72 2.11.2-2
  * rack-v2-Wireworks 2.0.0-2
  * rack-v2-XtremeSounds 2.2.18-2
  * rack-v2-coastal 2.0.2-2
  * rack-v2-forsitan 2.17.4-2
  * rack-v2-gotnosoft 2.0.3-2
  * rack-v2-kocmoc 2.1.0-2
  * rack-v2-voidbot 2.0.0-2
  * rack-v2-wildergarden 2.2.1-2
  * rasgo-modular 0.1.15-1
  * ratatouille 0.9.12-1
  * rustick 0.4.1-1
  * rustortion 0.3.1-1
  * satordist2 0.9.0-1
  * schismtracker 20261102-2
  * seq192 1.10.0-1
  * simple106 1.1.5-1
  * sitar 0.5.1-1
  * songrec 0.8.3-2
  * soundcraft 0.21.0-1
  * stagerig 0.1.123-1
  * stochas 1.4.0-5
  * stompbox 0.3.0-1
  * stompboxui 0.3.0-3
  * vimix 0.9.3-1
  * vmpc 0.9.21-1
  * xjadeo 0.8.15-6
  * ysfx-rejj 2.4.0-2
  * zestbay 1.2.13-1
  * zl-equalizer 1.4.2-2
  * zl-split 0.4.0-1

### News for october 2026
* new packages
  * bytebeat 1.2.1-1
  * ca-72 0.3.0-1
  * faderframe 0.36.0-1
  * frippertron 2.2.0-1
  * fsvr 0.8.4-1
  * ibniz 0.0.1-4
  * ibniz-rust 1.0.2-1
  * linux-performer 0.1.48-1
  * mtrak 0.8.0-1
  * mx44-rust 1.0.0-1
  * open-riff-box 0.9.1-2
  * qutecsound 7.4.4-3
  * rasgo-modular 0.1.7-1
  * s-rack 0.3.1-1
  * soundcraft 0.15.0-1
  * tone3000 0.0.12-1

* updated packages
  * BespokeSynth-weekly 1.3.10-42
  * JUCE 9.0.4-10
  * JUCE7 7.0.13-11
  * JUCE8 8.0.16-10
  * SocaLabs-plugins 20260710-6
  * ToneShiftEQ 1.3.0-1
  * a2core 0.3.0-2
  * airwindows 0.0.1-119
  * ampforge 0.5.0-1
  * amplitron 0.1.369-2
  * ams 2.2.1-6
  * cagire 0.2.5-1
  * context-free 3.5.0-1
  * csound-plugins7 7.0.0-1
  * csound7 7.0.0-3
  * dexed 1.1.0-4
  * dm-LFO 0.1.0-1
  * dm-SD1 0.1.1-1
  * dm-Spaceecho 0.1.7-1
  * dm-TubeScreamer 0.1.0-2
  * dm-Whammy 0.1.1-1
  * dm-bigmuff 0.0.9-1
  * dm-ds1 0.1.4-1
  * dm-fuzz 0.1.1-1
  * dm-graindelay 0.1.0-3
  * dm-rat 0.1.3-1
  * dm-repeat 0.1.1-1
  * dm-reverb 0.1.7-1
  * dm-shredmaster 0.1.3-1
  * dm-stutter 0.1.5-1
  * dm-vibrato 0.1.0-1
  * drumlabooh 13.0.0-2
  * drumrox-kits 6.0.0-7
  * fasttracker2 2.28-3
  * floe 2.0.4-2
  * gearmulator 2.2.27-1
  * geonkick 3.9.0-2
  * guitarmidi 3.2-3
  * hvcc 0.17.3-2
  * hydra-rust 0.0.1-21
  * hydrogen 1.2.7-12
  * infinite 1.0.0-4
  * jack-link 0.2.9-1
  * kernel-lqx-mao 7.2.8.lqx1-20
  * kernel-rt-mao 7.2.8.rt0-19
  * kernel-xan-mao 7.2.8.xan1-18
  * lesynth-fourier 1.4.0-1
  * libefsw 1.7.3-1
  * lmms-mao-weekly 1.2.99-53
  * lsp-plugins 1.2.37-1
  * luna-co-software 0.0.1-16
  * luppolo 1:0.1.5-1
  * lv2-triceratops 0.8.5-13
  * magda-core 0.20.7-5
  * maolan 0.4.0-1
  * maolan-plugins 0.1.2-1
  * mapmap 0.6.2-2
  * mod-host 0.10.6.f14a230-13
  * mod-midi-merger 0.1.2209dbf-1
  * muse 1:4.3-10
  * nanomsg 1.3.0-2
  * neothesia 0.5.1-1
  * noise-suppression-for-voice 1.22-4
  * non-mixer-xt 2.0.16-4
  * noteahead 10.0.0-1
  * ossia-score 3.9.0-4
  * padthv1 1.5.1-4
  * picoloop 0.80a-3
  * piper-tracker 0.0.1-2
  * premake5 5.0.0-1
  * projectM-extra-presets 1.0.0-4
  * projectM-mao 4.1.8-15
  * protracker2 1.93-4
  * python3-glcontext 3.1.0-1
  * python3-moderngl 5.13.0-1
  * qlcplus 5.3.0-1
  * qpitch 2.0-1
  * qtractor-mao 1.6.5-2
  * rack-v2-AISynthesis 2.1.0-2
  * rack-v2-AdrianKulik 2.11.2-2
  * rack-v2-Aluminium 2.3.1-2
  * rack-v2-AmbientModules 2.5.0-2
  * rack-v2-Animatek 2.5.10-2
  * rack-v2-ArhythmeticUnits-Fourier 2.2.1-2
  * rack-v2-Autodafe-DrumKit 2.0.6-2
  * rack-v2-BasicHumanTastes 2.0.0-2
  * rack-v2-Bearamin 2.1.1-2
  * rack-v2-C1-ChannelStrip 2.1.6-2
  * rack-v2-CVfunk 2.0.54-2
  * rack-v2-DanTSynth 2.0.3-2
  * rack-v2-DreamerDevelopment 2.1.3-2
  * rack-v2-DreamerHelp 2.1.2-2
  * rack-v2-EternalEclipseModular 2.11.0-2
  * rack-v2-GP 2.3.0-2
  * rack-v2-InfiniteNoise 2.0.5-2
  * rack-v2-JUDYIO 2.1.2-2
  * rack-v2-KautenjaDSP-RackNES 2.2.1-2
  * rack-v2-Leviathan 2.14.0-2
  * rack-v2-LydD-Modules 2.0.32-2
  * rack-v2-OhMyModular 2.0.0-2
  * rack-v2-RobotBoy 2.4.1-2
  * rack-v2-SFSSuper 2.0.3-2
  * rack-v2-SignalFunctionSet 2.22.0-2
  * rack-v2-StochasticTelegraph 2.0.29-2
  * rack-v2-Stoermelder-P1 2.7.0-2
  * rack-v2-Submit 2.23.0-2
  * rack-v2-TriggerFish-Elements 2.5.6-2
  * rack-v2-VostokInstruments 2.2.0-2
  * rack-v2-Xiehuo 2.3.0-2
  * rack-v2-akaudio 2.0.11-2
  * rack-v2-dbRackModules 2.7.0-2
  * rack-v2-forsitan 2.17.0-2
  * rack-v2-halfagiraf 2.2.0-2
  * rack-v2-tnn1t1s 2.0.1-2
  * rack-v2-voxglitch 2.49.0-2
  * rack-v2-wintoid 2.3.3-2
  * seq66 0.99.28-1
  * simple606 1.1.1-1
  * snd 26.8-4
  * songrec 0.8.0-1
  * splash 0.12.6-3
  * stagerig 0.1.87-1
  * tuxguitar 2.1.1-18
  * vimix 0.9.3-1
  * vmpc 0.9.19-1
  * voc 1.1.11-3
  * vocoder 1.1.2-1
  * wavetable 1.0.37-2
  * yadaw 0.11.6-2
  * ysfx-rejj 2.1.0-2
  * zestbay 1.1.2-1

### News for september 2026
* new packages
  * adlibtracker 2.4.25-1
  * infinite 0.4.5-2
  * luppolo 1.2-1
  * rustortion 0.3.0-1
  * seq 0.0.1-4
  * sova 0.1.1-1

* updated packages
  * BespokeSynth-weekly 1.3.10-39
  * JUCE 9.0.3-10
  * ToneShiftEQ 1.1.0-1
  * airwindows 0.0.1-116
  * bipscript 0.24-1
  * bipscript-ide 0.24-1
  * cabbage 2.10.0-5
  * cagire 0.2.2-1
  * chataigne 1.10.4-1
  * chuck 1.5.5.8-3
  * classicreverb-re02 1.1.1-1
  * classicreverb-re03 1.1.1-1
  * classicreverb-re04 1.1.1-1
  * cmajor 1.0.3209-1
  * csound7 7.0.0b17-3
  * darc.lv2 0.7.4-1
  * dpl.lv2 0.7.3-1
  * fasttracker2 2.24-3
  * fat1.lv2 0.8.11-1
  * faust 2.88.0-39
  * faustlive 2.5.19-2
  * fil4.lv2 0.8.13-1
  * firefly-synth-2 2.1.5-1
  * floe 2.0.3-2
  * flow 0.0.1-3
  * gearmulator 2.2.25-1
  * giada 1.6.0-2
  * glados 1.0-1
  * glslplugin 1.2-5
  * guitarmidi 3.0-3
  * hamburger 0.9-2
  * helio-workstation 3.18.0-2
  * hvcc 0.17.2-2
  * hydra-rust 0.0.1-13
  * iem-plugins 1.16.0-2
  * jc303 0.13.0-3
  * kernel-audio-tuned 1.0-10
  * kernel-rt-tests 2.11-2
  * kholorsstation 1.27.1-1
  * lmms-mao-weekly 1.2.99-51
  * lv2-avldrums-x42-plugin 0.7.6-3
  * magda-core 0.20.0-5
  * maolan 0.3.0-1
  * maolan-plugins 0.1.0-1
  * matrixmixer.lv2 0.4.10-2
  * meters.lv2 0.9.30-1
  * miniaudicle 1.5.5.8-3
  * mixtri.lv2 0.4.14-1
  * mod-host 0.10.6.f14a230-5
  * nanomsg 1.2.5-2
  * neothesia 0.5.0-1
  * neuralblender 1.3.9-1
  * nine-strip 0.1.6-1
  * noise-repellent 0.4.1-6
  * noteahead 8.0.0-1
  * o2 0.3.7-1
  * openwurli 0.9.0-1
  * padthv1 1.5.0-4
  * phaserotate.lv2 0.6.11-1
  * processing 4.5.7-3
  * protoplug 0.0.1-3
  * python-jack-client 0.5.7-17
  * qdelay 1.2.3-1
  * qtractor-mao 1.6.4-2
  * qutecsound 7.2.1-3
  * rack-v2-Aluminium 2.1.1-2
  * rack-v2-AmbientModules 2.3.1-2
  * rack-v2-Coalescent 2.4.0-2
  * rack-v2-EternalEclipseModular 2.10.0-2
  * rack-v2-FreezerLabs 2.0.1-2
  * rack-v2-GP 2.2.0-2
  * rack-v2-InfiniteNoise 2.0.4-2
  * rack-v2-MissingMileModular 2.0.0-2
  * rack-v2-SignalFunctionSet 2.21.0-2
  * rack-v2-Stoermelder-P1 2.6.0-2
  * rack-v2-Submit 2.22.0-2
  * rack-v2-TwinSlide 2.1.7-2
  * rack-v2-Venom 2.17.6-2
  * rack-v2-akaudio 2.0.10-2
  * rack-v2-bmbo 2.1.0-2
  * rack-v2-forsitan 2.16.1-2
  * rack-v2-halfagiraf 2.0.2-2
  * rack-v2-thereelpeet-seq 2.3.1-2
  * rack-v2-voxglitch 2.47.0-2
  * rack-v2-wintoid 2.3.2-2
  * receivemidi 1.6.2-3
  * redrose 0.6.12-2
  * resonarium 1:0.1.1-4
  * sendmidi 1.4.4-3
  * sg-323 1.2.0-2
  * simple106 1.1.2-1
  * simple303 1.0.0-1
  * simple606 1.1.0-1
  * sisco.lv2 0.9.14-1
  * sitar 0.3.0-1
  * snd 26.7-4
  * soundscaperenderer 0.6.1-2
  * spectra.lv2 0.6.9-1
  * spectrumworx 20260901-1
  * splash 0.12.6-1
  * stepseq.lv2 0.6.18-1
  * supercollider-sc3-plugins 3.14.1-5
  * traverso 0.49.6-5
  * tuna.lv2 0.6.10-1
  * uhhyouplugins 0.71.0-1
  * veejay-core 1.6.0-1
  * veejay-gui 1.6.0-4
  * veejay-server 1.6.0-5
  * vimix 0.9.2-1
  * vmpc 0.9.18-1
  * yadaw 0.11.3-1
  * zl-equalizer 1.4.1-2

### News for august 2026
* new packages
  * ampforge 0.4.0-1
  * gala 1.1.0-1
  * galdr 1.1.0-1
  * gjalla 1.0.0-1
  * maolan-plugins 0.0.3-1
  * loadbox 0.1.0-1
  * neuralblender 1.2.16-1
  * owmb 1.1.1-1
  * ppsvaulttracker 1.1.0-1
  * retrotrax 0.92.0-1
  * rusty-amp 0.2.14-1
  * spectrumworx 20260822-1
  * zestbay 0.8.6-1

* updated packages
  * BespokeSynth-weekly 1.3.10-36
  * JUCE 9.0.1-10
  * SN76489 1.1.10-4
  * SocaLabs-plugins 20260818-6
  * ToneShiftEQ 0.9.0-1
  * airwindows 0.0.1-113
  * amplitron 0.1.363-2
  * cagire 0.2.1-1
  * classicreverb-re04 1.1.0-1
  * darc.lv2 0.7.3-1
  * din 65.0.0-1
  * dpl.lv2 0.7.2-1
  * elektroid 3.4-1
  * element 1.2.0-1
  * fasttracker2 2.23-3
  * fat1.lv2 0.8.10-1
  * fil4.lv2 0.8.12-1
  * firefly-synth-2 2.1.4-1
  * freeeq8 2.3.1-1
  * grandorgue 3.18.0.0-7
  * hamburger 0.8-2
  * hvcc 0.17.0-2
  * jacktrip 3.0.1-2
  * jamulus 3.12.5-8
  * kernel-audio-tuned 1.0-8
  * kernel-lqx-mao 7.1.9.lqx1-20
  * kernel-rt-mao 7.1.9.rt0-19
  * kernel-xan-mao 7.1.9.xan1-18
  * libefsw 1.7.2-1
  * libreproc 14.2.8-1
  * lmms-mao-weekly 1.2.99-49
  * lsp-plugins 1.2.35-1
  * luna-co-software 0.0.1-15
  * lv2-avldrums-x42-plugin 0.7.5-3
  * magda-core 0.19.0-5
  * maolan 0.2.5-1
  * matrixmixer.lv2 0.4.9-2
  * mechanodd 0.3.1-1
  * meters.lv2 0.9.29-1
  * midish 1.5.0-1
  * mixtri.lv2 0.4.13-1
  * nam-juce 0.5.0-2
  * nanomsg 1.2.4-2
  * nextstudio 0.0.5a-1
  * nine-strip 0.1.3-1
  * noise-repellent 0.3.2-5
  * noteahead 7.2.1-1
  * organ 1.0.14-5
  * phaserotate.lv2 0.6.10-1
  * piano 1.0.14-3
  * qmidiarp 0.7.5-21
  * rack-v2-Aluminium 2.0.2-2
  * rack-v2-AmbientModules 2.1.1-2
  * rack-v2-Animatek 2.5.8-2
  * rack-v2-BCNmodular 2.3.0-2
  * rack-v2-BerserkAudio 2.1.0-2
  * rack-v2-ChordChemist 2.0.3-2
  * rack-v2-CountModula 2.6.0-2
  * rack-v2-EternalEclipseModular 2.9.2-2
  * rack-v2-InfiniteNoise 2.0.3-2
  * rack-v2-JW-Modules 2.0.45-2
  * rack-v2-Kalliste 2.0.1-2
  * rack-v2-Keeos 2.0.0-2
  * rack-v2-Leviathan 2.9.1-2
  * rack-v2-MindMeldModular 2.5.1-2
  * rack-v2-MockbaModular 2.0.2-2
  * rack-v2-ModularMooch 2.1.1-2
  * rack-v2-NTRWabot 2.10.0-2
  * rack-v2-Quostate 2.2.2-2
  * rack-v2-SignalFunctionSet 2.18.1-2
  * rack-v2-StochasticTelegraph 2.0.28-2
  * rack-v2-Submit 2.21.0-2
  * rack-v2-TriggerFish-Elements 2.5.4-2
  * rack-v2-Venom 2.16.2-2
  * rack-v2-VitaocyThings 2.0.0-2
  * rack-v2-VocalLamma 2.2.0-2
  * rack-v2-Volders 2.1.2-2
  * rack-v2-akaudio 2.0.7-2
  * rack-v2-bmbo 2.0.0-2
  * rack-v2-computerscare 2.3.11-2
  * rack-v2-forsitan 2.13.3-2
  * rack-v2-phrasing-module 2.2.0-2
  * rack-v2-piruetas-popusintes 2.2.0-2
  * rack-v2-shapetaker 2.2.1-2
  * rack-v2-voxglitch 2.44.0-2
  * rack-v2-wintoid 2.2.1-2
  * resonarium 1:0.1.0-4
  * rivendell 4.5.0-1
  * seq66 0.99.27-1
  * sisco.lv2 0.9.13-1
  * sitar 0.3.0-1
  * snd 26.6-4
  * songrec 0.7.5-1
  * spectra.lv2 0.6.8-1
  * stepseq.lv2 0.6.17-1
  * tuna.lv2 0.6.9-1
  * vmpc 0.9.17-1
  * voc 1.1.10-3
  * vst3sdk 3.8.1-1
  * wavetable 1.0.36-2
  * yadaw 0.10.8-1
  * ysfx 0.0.47-2
  * zl-equalizer 1.3.1-2

### News for july 2026
* new packages
  * cagire 0.2.0-1
  * LMTR 0.4.5-1
  * clap-validator 0.4.1-1
  * glados 0.0.1-1
  * hydra-rust 0.0.1-1
  * mechanodd 0.3.0-1
  * morpheus6 0.4.7-1
  * tetraop 1.0.3-1
  * zanhyang6 0.8.7-1

* updated packages
  * BespokeSynth-weekly 1.3.10-34
  * JUCE 8.0.15-10
  * SN76489 1.1.8-4
  * SocaLabs-plugins 20260727-6
  * ToneShiftEQ 0.6.0-1
  * airwindows 0.0.1-111
  * amplitron 0.1.360-2
  * audiveris 5.11.0-1
  * bombaz 1.0.1-2
  * boreas 0.1.0-1
  * clap 1.2.10-1
  * cmajor 1.0.3177-1
  * coddle 0.0.1-1
  * cstop 2.0.1-1
  * eko 8.0.0-1
  * fasttracker2 2.22-3
  * filtr 1.3.0-2
  * floe 2.0.2-2
  * freeeq8 2.3.1-1
  * gearmulator 2.2.9-1
  * hamburger 0.7.1-2
  * jamin 0.98.9-4
  * jamulus 3.12.3-8
  * jmidiracc 0.0.1-1
  * js80p 4.1.1-1
  * komposter 0.1-2
  * konfyt 1.8.0-3
  * lmms-mao-weekly 1.2.99-46
  * luna-co-software 0.0.1-13
  * lv2-neural-amp-modeler 0.2.3-1
  * magda-core 0.17.1-5
  * maolan 0.2.4-1
  * midi-ble-rt 0.9.5-2
  * neuralrack 0.4.0-1
  * noteahead 6.0.0-1
  * openwurli 0.6.0-1
  * organ 1.0.11-5
  * patchichi 0.5.0-1
  * piano 1.0.11-3
  * pluginval 1.0.4-4
  * processing 4.5.6-3
  * projectM-mao 4.1.7-15
  * protracker2 1.92-4
  * qtractor-mao 1.6.2-2
  * rack-v2-AISynthesis 2.0.1-2
  * rack-v2-Aerodyne 2.0.0-2
  * rack-v2-Avalanche 2.0.0-2
  * rack-v2-BCNmodular 2.2.0-2
  * rack-v2-BerserkAudio 2.0.1-2
  * rack-v2-Bruer 2.0.3-2
  * rack-v2-CVfunk 2.0.48-2
  * rack-v2-Cella 2.11.1-2
  * rack-v2-ChaoticInstruments 2.0.0-2
  * rack-v2-Coalescent 2.3.0-2
  * rack-v2-Corpus 2.0.0-2
  * rack-v2-CosineKitty-Sapphire 2.6.007-2
  * rack-v2-EternalEclipseModular 2.7.1-2
  * rack-v2-ForgeAudio-AnalogSeries 2.0.1-2
  * rack-v2-HamptonHarmonics 2.0.3-2
  * rack-v2-JW-Modules 2.0.43-2
  * rack-v2-Leviathan 2.8.0-2
  * rack-v2-LoudNumbers 2.1.0-2
  * rack-v2-LydD-Modules 2.0.30-2
  * rack-v2-ModularMooch 2.1.0-2
  * rack-v2-NTRWabot 2.9.7-2
  * rack-v2-NoSuchDevice 2.1.4-2
  * rack-v2-OPC-OctobIR 2.2.0-2
  * rack-v2-Ohmer 2.6.13-2
  * rack-v2-QualiaSense 2.0.0-2
  * rack-v2-QuestionableDinner 2.1.8-2
  * rack-v2-RoomiFields 2.1.2-2
  * rack-v2-SickoCV 2.7.10-2
  * rack-v2-SignalFunctionSet 2.16.3-2
  * rack-v2-StochasticTelegraph 2.0.27-2
  * rack-v2-Stoermelder-P1 2.5.0-2
  * rack-v2-Submit 2.16.1-2
  * rack-v2-akaudio 2.0.4-2
  * rack-v2-bikeshed 2.1.2-2
  * rack-v2-computerscare 2.3.3-2
  * rack-v2-dbRackModules 2.6.2-2
  * rack-v2-forsitan 2.7.0-2
  * rack-v2-not-things 2.0.8-2
  * rack-v2-phrasing-module 2.0.0-2
  * rack-v2-piruetas-popusintes 2.0.0-2
  * rack-v2-swv-guitar-tools 2.1.0-2
  * rack-v2-tapestry 2.1.0-2
  * rack-v2-tnn1t1s-ghost 2.1.2-2
  * receivemidi 1.6.1-3
  * rustick 0.3.3-1
  * rustydrumgizmo 0.3.3-1
  * satordist2 0.6.5-1
  * sendmidi 1.4.3-3
  * seq 0.0.1-1
  * seq66 0.99.26-1
  * sitar 0.3.0-1
  * six-sines 1.2.1-3
  * snd 26.5-4
  * sonic-pi 4.6.0-13
  * spek 0.8.5-2
  * splash 0.12.4-1
  * tenacity 1.3.5-1
  * tuxguitar 2.1.0-18
  * vmpc 0.9.15-1
  * voc 1.1.8-3
  * wavetable 1.0.34-2
  * ysfx 0.0.46-2

### News for june 2026
* new packages
  * a2core 0.0.1-1
  * audio-topology-profile 1.0-6
  * boreas 0.0.2-1
  * midi-ble-rt 0.8.1-2
  * ml7 0.0.1-1
  * nodebox 3.1.0-2
  * patchage 1.0.10-1
  * nextstudio 0.0.2a-1
  * wstd-mseq 1.0.1-1

* updated packages
  * BambooTracker 0.6.5-1
  * BespokeSynth-weekly 1.3.10-31
  * Carla-mao 1:2.5.10-7
  * JUCE 8.0.14-10
  * amplitron 0.1.355-2
  * azr3-jack 2.0.0-2
  * clap 1.2.9-1
  * context-free 3.4.3-1
  * dexed 1.0.1a-4
  * dm-graindelay 0.0.5-3
  * drumcraker 1.3.4-1
  * element 1.1.0-1
  * ganv 1.8.2-1
  * giada 1.5.0-2
  * grains-of-sand 0.0.1-1
  * grandorgue 3.17.3.0-7
  * guitarmidi 2.2-3
  * hamburger 0.6-2
  * hvcc 0.16.2-2
  * jamulus 3.12.2-8
  * js80p 4.1.0-1
  * kernel-audio-tuned 1.0-6
  * kernel-rt-mao 7.0.12.rt0-13
  * leiningen 2.13.0-1
  * libefsw 1.6.3-1
  * lmms-mao-weekly 1.2.99-41
  * lsp-plugins 1.2.33-1
  * lv2-gxmrfreeze 0.5-1
  * lv2-mrfreeze 0.1-1
  * lv2-neural-amp-modeler 0.2.1-1
  * magda-core 0.13.0-2
  * maolan 0.2.1-1
  * nebula-de-esser 3.3.0-1
  * niner 1.0.1-1
  * noteahead 4.1.0-1
  * ossia-score 3.8.2-3
  * processing 4.5.5-3
  * protracker2 1.90-4
  * puredata 0.56.4-4
  * python-arpeggio 2.0.3-1
  * python-wstd2daisy 0.5.2-1
  * python3-soundfile 0.13.1-1
  * qlcplus 5.2.2-1
  * qmidictl 1.0.3-1
  * qmidinet 1.0.2-1
  * qpitch 1.3.1-1
  * qtractor-mao 1.6.1-2
  * rack-v2-Animatek 2.5.4-2
  * rack-v2-BCNmodular 2.1.1-2
  * rack-v2-Befaco 2.11.0-2
  * rack-v2-CosineKitty-Sapphire 2.6.005-2
  * rack-v2-JW-Modules 2.0.39-2
  * rack-v2-Leviathan 2.5.2-2
  * rack-v2-Moffenzeef 2.6.1-2
  * rack-v2-SickoCV 2.7.9-2
  * rack-v2-SignalFunctionSet 2.13.0-2
  * rack-v2-Sticksy 2.0.0-2
  * rack-v2-Stoermelder-P1 2.4.1-2
  * rack-v2-Submit 2.15.3-2
  * rack-v2-TC-Wurl 2.0.1-2
  * rack-v2-Zoxnoxious 2.0.9-2
  * rack-v2-dbRackModules 2.6.1-2
  * rack-v2-tnn1t1s-ghost 2.1.1-2
  * ripplerx 1.5.19-1
  * rokerpack 1.1.1-1
  * rosegarden4 26.06-4
  * rustydrumgizmo 0.1.2-1
  * satordist 0.0.1-1
  * saugns 0.5.7c-1
  * seq66 0.99.25-1
  * sitar 0.0.6-1
  * snd 26.4-4
  * songrec 0.7.4-1
  * tuxguitar 2.0.1-17
  * vmpc 0.9.13-1
  * yadaw 0.9.2-1
  * zl-equalizer 1.2.2-2



### News for mai 2026

* new packages
  * boutronique 0.0.1-1
  * cdp 8.0-2
  * classicreverb-re02 0.0.1-1
  * classicreverb-re03 0.0.1-1
  * classicreverb-re04 0.0.1-1
  * dsp4guitar 1.1-1
  * ladspa-bs2b 0.9.1-1
  * ladspa-clipper 1.0-1
  * ladspa-foo-plugins 1.2.1-1
  * ladspa-lemux 0.2-1
  * ladspa-lgv 0.1-1
  * ladspa-njl 0.2.1-1
  * ladspa-trigger 20080510-1
  * ladspa-wubflip 1-1
  * nebula-cluster 1.0.0-1
  * nebula-de-esser 3.2.0-1
  * nebula-delay 1.2.0-1
  * nebula-stereo-delay 1.2.0-1
  * nine-strip 0.1.2-1
  * niner 0.7.9-1
  * qpitch 1.2.2-1
  * rokerpack 1.1.0-1
  * spicefx 0.0.1-1
  * spiro 0.0.1-1

* updated packages
  * BespokeSynth-weekly 1.3.10-26
  * Carla-mao 1:2.5.10-6
  * JUCE 8.0.13-10
  * SN76489 1.1.5-4
  * SocaLabs-plugins 20260503-6
  * SoundThread 0.4.0b-2
  * airwin2rack 2.12.0-3
  * airwindows 0.0.1-109
  * amplitron 0.1.304-2
  * atlas-06-synthesizer 0.0.1-2
  * clap 1.2.8-1
  * din 64.2.0-1
  * drumgroovepro 1.0.0-1
  * drumlabooh 12.2.0-2
  * drumrox-kits 5.0.0-7
  * fasttracker2 2.19-3
  * firefly-synth-2 2.1.3-1
  * freeeq8 2.3.0-1
  * gearmulator 2.2.6-1
  * giada 1.4.2-2
  * guitarmidi 2.1-3
  * hvcc 0.16.0-2
  * jack-link 0.2.7-1
  * jamulus 3.12.1-8
  * js80p 4.0.2-1
  * kernel-audio-tuned 1.0-4
  * kernel-lqx-mao 6.19.14.lqx1-14
  * kernel-xan-mao 6.19.14.xan1-12
  * libbs2b 3.1.0-1
  * libefsw 1.6.2-1
  * lmms-mao-weekly 1.2.99-40
  * luna-co-software 0.0.1-11
  * lv2-toobamp-plugins 1.2.77-2
  * magda-core 0.9.2-2
  * maolan 0.1.1-1
  * mod-gxpitchshifter 1.0.4-1
  * neuralrack 0.3.3-1
  * noise-suppression-for-voice 1.21-4
  * non-mixer-xt 2.0.15-4
  * noteahead 3.1.0-1
  * openwurli 0.5.1-1
  * orca-lang 0.1.0.9df9786-6
  * organ 1.0.7-5
  * piano 1.0.8-3
  * polyphone 2.6.0-4
  * rack-v2-Astravox 2.0.3-2
  * rack-v2-BCNmodular 2.1.0-2
  * rack-v2-Befaco 2.10.0-2
  * rack-v2-CVfunk 2.0.43-2
  * rack-v2-JW-Modules 2.0.38-2
  * rack-v2-OrangeLine 2.4.14-2
  * rack-v2-OuroborosModules 2.2.3-2
  * rack-v2-PatchableDevices 2.0.1-2
  * rack-v2-QuestionableDinner 2.1.7-2
  * rack-v2-SignalFunctionSet 2.10.1-2
  * rack-v2-SillySounds 2.1.1-2
  * rack-v2-SphericalSoundSocietyFree 2.0.0-2
  * rack-v2-StochasticTelegraph 2.0.26-2
  * rack-v2-Stoermelder-P1 2.4.0-2
  * rack-v2-TeknoLogical 2.0.6-2
  * rack-v2-VostokInstruments 2.1.0-2
  * rack-v2-WaveOfHormuz 2.2.0-2
  * rack-v2-computerscare 2.2.5-2
  * rack-v2-swv-guitar-tools 2.0.3-2
  * redrose 0.6.11-2
  * saugns 0.5.7b-1
  * schismtracker 20260524-2
  * smoothir 0.3-1
  * splash 0.12.2-1
  * stompbox 0.2.2-1
  * stompboxui 0.2.2-1
  * supercollider-sc3-plugins 3.14.0-5
  * ultramaster-kr106 2.5.13-1
  * vimix 0.9.1a-1
  * vmpc 0.9.11-1
  * voc 1.1.5-3
  * wavetable 1.0.32-2
  * wineasio 1.3.0-3.fc43
  * yabridge 5.1.1-8
  * yadaw 0.8.5-1
  * zl-equalizer 1.2.0-2

### News for april 2026

* new packages
  * drummock 0.0.1-1
  * muse 1:4.2.1-10
  * rokerpack 1.0.0-1
  * smoothir 0.1-1
  * vimix 0.9.0-1
  * yabridge-tui 0.2.1-2
  * yadaw 0.7.11-1

* updated packages
  * BespokeSynth-weekly 1.3.10-23
  * Carla-mao 1:2.5.10-5
  * Rack-v2 2.6.6-7
  * SN76489 1.1.5-4
  * SocaLabs-plugins 20260503-6
  * actuate 1.4.5-1
  * airwindows 0.0.1-108
  * amplitron 0.1.164-2
  * balance.lv2 0.7.1-1
  * chibitracker 0.0.1-1
  * chuck 1.5.5.8-2
  * cloudreverb 0.5-2
  * darc.lv2 0.7.2-1
  * din 63.0.0-1
  * dpl.lv2 0.7.1-1
  * drumcraker 1.3.3-1
  * fasttracker2 2.19-3
  * fat1.lv2 0.8.9-1
  * fil4.lv2 0.8.11-1
  * freeeq8 2.2.0-1
  * gearmulator 2.2.3-1
  * grandorgue 3.17.2.0-7
  * hydrogen-drumkits 0.9.6-6
  * jacktrip 3.0.0-2
  * jamulus 3.12.0-8
  * jjazzlab 5.2.1-2
  * ladspa-aweight 0.3.0-1
  * ladspa-vocoder 0.4-1
  * ladspa-wasp 0.1.5-1
  * libefsw 1.6.1-1
  * libreproc 14.2.7-1
  * lmms-mao-weekly 1.2.99-36
  * luna-co-software 0.0.1-9
  * lv2-avldrums-x42-plugin 0.7.4-3
  * lv2-toobamp-plugins 1.2.74-2
  * magda-core 0.6.1-1
  * maolan 0.0.7-1
  * matrixmixer.lv2 0.4.8-2
  * meters.lv2 0.9.28-1
  * midifilter.lv2 0.7.7-1
  * millisecond 0.2.3-1
  * miniaudicle 1.5.5.8-2
  * mixtri.lv2 0.4.12-1
  * node-sound 5.5.0-1
  * noteahead 2.1.0-1
  * organ 1.0.7-5
  * padthv1 1.4.2-4
  * patchance 1.4.0-1
  * phaserotate.lv2 0.6.9-1
  * piano 1.0.8-3
  * pluginval 1.0.4-3
  * polyphonic-pitch-detector-for-guitars 0.0.1-2
  * protoplug 0.0.1-1
  * protracker2 1.88-4
  * rack-v2-AlteredStateMachines 2.0.1-2
  * rack-v2-Animatek 2.5.0-2
  * rack-v2-ChordChemist 2.0.2-2
  * rack-v2-DanTSynth 2.0.2-2
  * rack-v2-DogmanDevices 2.0.1-2
  * rack-v2-HetrickCVGPL 2.0.0-2
  * rack-v2-JW-Modules 2.0.33-2
  * rack-v2-Leviathan 2.3.12-2
  * rack-v2-LydD-Modules 2.0.22-2
  * rack-v2-Moffenzeef 2.6.0-2
  * rack-v2-NewtronAudio 2.0.1-2
  * rack-v2-OuroborosModules 2.2.2-2
  * rack-v2-RexAudio 2.0.1-2
  * rack-v2-SanguineMutants 2.6.11-2
  * rack-v2-SignalFunctionSet 2.9.1-2
  * rack-v2-Stoermelder-P1 2.3.1-2
  * rack-v2-Venom 2.15.0-2
  * rack-v2-computerscare 2.1.16-2
  * rack-v2-dbRackModules 2.6.0-2
  * rack-v2-forsitan 2.2.1-2
  * rack-v2-hrubix 2.0.0-2
  * rack-v2-modular80 2.0.4-2
  * rack-v2-not-things 2.0.6-2
  * raysession 0.18.0-5
  * saugns 0.5.7-1
  * schismtracker 20251014-2
  * seq66 0.99.24-1
  * sisco.lv2 0.9.11-1
  * snd 26.3-4
  * spectra.lv2 0.6.7-1
  * stepseq.lv2 0.6.15-1
  * tascar 0.237.1-1
  * tuna.lv2 0.6.8-1
  * uhhyouplugins 0.70.0-1
  * ultramaster-kr106 2.5.12-1
  * vmpc 0.9.4-1
  * voc 1.1.5-3
  * wavetable 1.0.32-2
  * zl-equalizer 1.1.1-2

### News for march 2026

* new packages
  * kernel-audio-tuned 1.0-2
  * amplitron 0.1.71-1
  * ultramaster-kr106 2.4.6.2-1
  * luma 0.0.1-2
  * luna-co-software 0.0.1-8
  * maolan 0.0.5-1
  * openwurli 0.4.0-1

* updated packages
  * 6PM 0.9-2
  * AMB1-plugins 0.3.0-1
  * AnalogTapeModel 2.11.4-1
  * BAngr 1.6.4-2
  * BYOD 1.3.0-2
  * BatLib 1:0.1-2
  * BespokeSynth 1.3.0-4
  * BespokeSynth-examples 1.0.0-7
  * BespokeSynth-weekly 1.3.10-19
  * Carla-mao 1:2.5.10-4
  * ChowCentaur 1.4.0-1
  * ChowKick 1.2.0-1
  * ChowMatrix 1.3.0-1
  * ChowMultiTool 1.1.0^git20240624.2d77bdc-1
  * ChowPhaser 1.1.1-1
  * DIE-Plugins 1.1-1
  * DISTRHO-Ports 1.1.0-4
  * FoxDot 1:0.8.11-2
  * FoxDotQuark 1:0.1-2
  * GxPlugins 1.0-2
  * HOA3-plugins 0.3.0-1
  * IanniX 0.9.20.fd6df51-5
  * Ildaeil 1.3-1
  * Impro-Visor 10.2-3
  * ImpulseLoader 0.4-1
  * ImpulseLoaderStereo 0.3-1
  * JUCE 8.0.12-10
  * JUCE5 5.4.7-3
  * JUCE60 6.0.8-6
  * JUCE61 6.1.6-7
  * JUCE7 7.0.12-11
  * LinVst 4.9-4
  * PySimpleGUI 4.60.3-1
  * REV-plugins 0.8.1-1
  * Rack-v1 1.1.6-13
  * Rack-v2 2.6.6-7
  * SN76489 1.1.2-4
  * SNB-IR 1.0.0-2
  * STE-plugins 0.0.2-1
  * SimpleSysexxer 0.3-1
  * SocaLabs-plugins 20260213-6
  * ToneTwistPlugs 0.8-1
  * VL1-emulator 1.1.0.0-2
  * WAH-plugins 0.1.0-1
  * ZLFO 0.1.3-1
  * actuate 1.4.3-1
  * adlplug 1.0.2-6
  * adt 0.2.2-1
  * aeolus 0.10.4-1
  * aeolus_plugin 0.3.0-4
  * aether 1.2.1-1
  * aida-x 1.1.0-1
  * airwin2rack 2.12.0-2
  * airwindows 0.0.1-107
  * aliki 0.3.0-1
  * aloop 0.4-1
  * alsa-scarlett-gui 0.5.1-2
  * alsacap 1.0-1
  * ambdec 0.7.1-1
  * ampg 0.2.0-1
  * ams 2.2.1-8
  * ams-lv2 1.2.2-3
  * amsynth 1.13.4-3
  * amuc 1.7.355f024-3
  * annulus 1.0.0-1
  * arpligner 0.0.1-1
  * atlas-06-synthesizer 0.0.1-1
  * audibleplanets 1.2.3-2
  * audibleplanets-extra-presets 1.0.0-1
  * audio-effects 1.0.0-2
  * audiveris 5.10.2-1
  * azi 1.0-2
  * azr3-jack 1.2.3-2
  * balance.lv2 0.7.0-1
  * bandshed-drumkits 0.0.1-1
  * bassman-preamp 0.5.0-2
  * bbc-vamp-plugins 1.1-2
  * beataligninglooper 0.0.1-2
  * beatroot-vamp 1.0-2
  * beatslash-lv2 1.0.6.5886aeb-2
  * bedroomstudio 1.0.0-2
  * bipscript 0.23-1
  * bipscript-ide 0.23-1
  * birdhouse 0.1.2-1
  * bitKlavier 3.4-112
  * blackbird 0.1.0-1
  * blocks 0.1-3
  * bluez-mao 5.79-1
  * bombaz 1.0.0-2
  * boomer 0.0.1-1
  * borg-er-3 1.0.4-1
  * boris-granular-station 0.0.1-2
  * bridgelite 1.0.5-2
  * brutefir 1.0o-1
  * cabbage 2.10.0-4
  * cacophony 0.2.7-1
  * camomile 1.0.8-1
  * caps-lv2 0.9.26.250844a-1
  * cardinal 26.02-2
  * cchorus 2.2.0-1
  * cepstral-pitchtracker 1.0-2
  * cetone-synth 0.0.1-1
  * cetone-synth-light 0.0.1-1
  * cetone033-synth 0.0.1-1
  * chaffverb 0.2.3-1
  * chameleon 1.2-2
  * chataigne 1.10.3-1
  * chiptrack 0.5-1
  * chordv 1.2-1
  * chuck 1.5.5.7-2
  * clap 1.2.7-1
  * clap-info 1.2.2-1
  * clap-validator 0.3.2-1
  * cloudreverb 0.4.1-2
  * common-music 3.10.2-3
  * controlfilter.lv2 0.5.1-1
  * coppwr 1.7.1-1
  * cqvamp 1.1-2
  * crushfuzz 0.2.0-1
  * csound 6.18.1-12
  * csound-plugins 1.0.2-1
  * cstop 2.0.0-1
  * cwiid 0.6.00-36.20100505gitfadf11
  * cyclone 0.1.3-1
  * darc.lv2 0.7.1-1
  * delay-architect 0.1-2
  * delirion 1.1.0-1
  * dexed 1.0.1a-2
  * dexed-extra-presets 1.0.1-3
  * dfjpverb 0.2.2-1
  * dfzitarev1 0.2.6-1
  * dgedit 0.10.0-2
  * digital-audio-effects 0.0.1-2
  * digitsvst 0.0.1-1
  * din 59.0.0-1
  * distb 0.2.0-1
  * distb 0.2.0-1
  * dm-LFO 0.0.5-1
  * dm-Reverse 0.0.6-1
  * dm-SD1 0.1.0-1
  * dm-Spaceecho 0.1.6-1
  * dm-TimeWarp 0.0.1-2
  * dm-TubeScreamer 0.0.7-2
  * dm-Whammy 0.1.0-1
  * dm-bigmuff 0.0.8-1
  * dm-ds1 0.1.3-1
  * dm-fuzz 0.1.0-1
  * dm-graindelay 0.0.5-2
  * dm-octaver 0.0.5-1
  * dm-rat 0.1.2-1
  * dm-repeat 0.1.0-1
  * dm-reverb 0.1.6-1
  * dm-seq 0.0.2-1
  * dm-shredmaster 0.1.2-1
  * dm-stutter 0.1.4-1
  * dm-vibrato 0.0.9-1
  * dpf-plugins 1.7-3
  * dpl.lv2 0.7.0-1
  * dragonfly-reverb 3.2.10-3
  * drmr 1.0.0.2879121-3
  * drops 1.0.b2-1
  * drumcraker 1.3.0-1
  * drumelidrum 0.2.0-1
  * drumgizmo 0.9.20-2
  * drumgroovepro 0.9.9-1
  * drumlabooh 12.1.0-2
  * drumrox 3.3.1-1
  * drumrox-kits 4.0.0-7
  * dxsyx 0.0.1.efb54c0-1
  * ebumeter 0.5.1-1
  * ecasound 1:2.9.3-1
  * eko 7.1.0-1
  * elektroid 3.3.2-1
  * element 1.0.0b2-1
  * emissioncontrol2 1.2-1
  * enover 1.0-1
  * enscribe 0.1.0-1
  * equis 0.7.1-1
  * eteroj.lv2 0.10.0-3
  * famitracker 1.0.0-1
  * fasttracker2 2.13-3
  * fat1.lv2 0.8.8-1
  * fatfrog 1.0.0-1
  * faust 2.83.1-39
  * faust 2.85.5-39
  * faustlive 2.5.19-1
  * faustworks 0.0.1-1
  * fil4.lv2 0.8.10-1
  * filtr 1.1.0-2
  * filurep 0.2.0-1
  * fire 1.5.0b-2
  * firefly-synth 1.9.9-1
  * firefly-synth-2 2.1.2-1
  * floe 1.1.2-2
  * fluida 0.9.5-1
  * fluidsynth-dssi 1.0.0-24
  * fmit 1.2.14-13
  * foam-synth 0.1.3-1
  * fogpad 1.0.3-1
  * freeeq8 2.1.0-1
  * frequalizer 1.0.0-2
  * furnace 0.6.8.3-4
  * fuzzb 0.2.0-1
  * fverb 0.0.1-1
  * gammou 0.8.1-2
  * gate12 1.3.3-2
  * gearmulator 2.2.2-1
  * geonkick 3.7.0-2
  * geraintluff_ysfx 0.0.1-2
  * giada 1.4.0-2
  * gigedit 1.1.1-2
  * glslplugin 1.2-2
  * gmsynth.lv2 0.6.4-1
  * gnomedistort2 1.0.0-1
  * goatracker 2.77-2
  * grainbow 1.0.3-2
  * grandorgue 3.17.1.1-7
  * gtick 0.5.5-1
  * guitarix 0.47.0-10
  * guitarmidi 1.6-2
  * guitarsynth 0.1-1
  * gula 0.1-1
  * gxtuner 3.0.792d453-3
  * hamburger 0.5-2
  * harmonigon 0.1.2-1
  * harvid 0.9.1-4
  * helio-workstation 3.17.0-2
  * hera 0.0.1-2
  * hexter-dssi 1.1.1-4
  * hivelytracker 1.9-1
  * horgand 1.15.0-1
  * hvcc 0.15.0-2
  * hvcc_0_10 0.10.0-2
  * hybridreverb2 2.1.2-1
  * hydrogen 1.2.6-12
  * hydrogen-drumkits-2 0.9.6-1
  * iem-plugins 1.15.0-2
  * impulse-response 1.0.1-2
  * infamousPlugins 0.3.2-2
  * jack-director 0.1.1-1
  * jack-link 0.2.6-1
  * jack-oscillator 0.1-1
  * jack_capture 0.9.73-17
  * jack_delay 0.4.2-1
  * jack_mixer 19-1
  * jack_utils 0.0.1-1
  * jackass 1.1-1
  * jackctlmmc 4-22
  * jackmidi2osc 0.2-1
  * jacktrip 2.7.2-2
  * jamesdsp 2.7.4-2
  * jamin 0.98.9-2
  * jamulus 3.11.0-8
  * jc303 0.12.3-3
  * jconvolver-reverbs 0.8.7-1
  * jdrummer 1.5-1
  * jjazzlab 5.1-2
  * jm2cv 0.1-2
  * jmatconvol 0.5.2-1
  * jnoisemeter 0.4.1-1
  * joepvanlier_ysfx 0.2.0-1
  * js80p 4.0.1-1
  * juceopl 1.0.1-2
  * june21 0.9.6-1
  * karmaviz 0.0.1-1
  * kernel-lqx-mao 6.18.16.lqx1-14
  * kernel-rt-tests 2.10-2
  * kernel-xan-mao 6.18.16.xan1-12
  * kholorsstation 1.26.2-1
  * kluppe 0.6.20-1
  * klystrack 1.7.6-4
  * komposter 0.1-1
  * konfyt 1.6.2-3
  * ladspa-blepco 0.1.0-1
  * ladspa-invada 0.3.1-1
  * ladspa-leet 0.2-1
  * ladspa-omins 0.2.0-1
  * ladspa-pvoc 0.1.12-1
  * ladspa-t5-plugins 1.8-1
  * ladspa-twk 0.0.1-1
  * lebiniou-data 3.67.0-5
  * leiningen 2.12.0-1
  * lenmus 6.0.1-2
  * lesynth-fourier 1.2.0-1
  * letsdist 0.2.0-1
  * letsdist 0.2.0-1
  * libaudec-devel 0.3.4-1
  * libbacktrace-devel 0.0.1-1
  * libcoverart 1.0.0-4
  * libcyaml 1.4.2-3
  * libefsw 1.5.1-1
  * libgig 4.3.0-1
  * liblscp 0.9.4-1
  * libsmf 1.4-8
  * libtess2 1.0.2-1
  * libtimecode 0.1.0-1
  * line 0.6.1-1
  * linux-show-player 0.6.5-1
  * linuxsampler 2.1.1-2
  * littlefly 1.0.0-1
  * livecd-tools-mao 31.0-8
  * lmms-mao-weekly 1.2.99-34
  * lms 0.0.1-1
  * loopidity 0.14.026-1
  * loopino 0.9.6-2
  * lpd8editor 0.0.18-1
  * lsp-plugins 1.2.29-1
  * ltc-tools 0.7.0-1
  * lv2-BChoppr 1.12.8-3
  * lv2-BHarvestr 0.1.0-4
  * lv2-BJumblr 1.6.8-3
  * lv2-BOops 1.8.2-3
  * lv2-BSEQuencer 1.8.10-2
  * lv2-BSchaffl 1.4.10-2
  * lv2-BShapr 0.13-2
  * lv2-BSlizr 1.2.16-3
  * lv2-EQ10Q-plugins 2.2-8
  * lv2-GxMatchEQ 0.1.f1c3f4b-2
  * lv2-GxReverseDelay 0.1.c45294d-1
  * lv2-MelMatchEQ 0.1-1
  * lv2-aidadsp 0.95-1
  * lv2-airwindows 34.0-1
  * lv2-artyfx-plugins 1.3.1-0.12
  * lv2-audio-to-cv-pitch 0.1-1
  * lv2-avldrums-x42-plugin 0.7.3-3
  * lv2-avw-plugins 0.0.8-19
  * lv2-collisiondrive 0.1-1
  * lv2-cv-to-cc 0.1-1
  * lv2-dexed 0.9.2.32cce1e-1
  * lv2-dkbuilder-guitarix-lv2-plugins 1.0.1-1
  * lv2-euclidean-rhythms 0.1.1-1
  * lv2-fil-plugins 2.0-13
  * lv2-fomp-plugins 1.2.4-14
  * lv2-foo-yc20-plugins 1.3.0-1
  * lv2-fps-plugins 1.0beta3-1
  * lv2-freeze 0.2.0-1
  * lv2-gtk-ui-bridge 0.1-1
  * lv2-gula-plugins 0.0.1-1
  * lv2-harmonizer 0.0.1-1
  * lv2-invada-plugins 1.2.0-29
  * lv2-ir 1.3.4-1
  * lv2-kn0ck0ut 1.12-1
  * lv2-loop192 0.1.0-1
  * lv2-mephisto 0.18.2-1
  * lv2-metaltone 0.1-1
  * lv2-neural-amp-modeler 0.1.8-1
  * lv2-neural-amp-modeler-ui 0.0.1-2
  * lv2-noise-repellent 0.2.5-5
  * lv2-polylv2 0.0.1-2
  * lv2-russolo 0.0.1-1
  * lv2-screcord-plugin 0.2-3
  * lv2-slowmo 0.1-1
  * lv2-stereo-mixer 0.1-1
  * lv2-toobamp-plugins 1.1.61-2
  * lv2-triceratops 0.5.0-13
  * lv2file 0.95-1
  * lv2lint 0.2.0-4
  * lvtk 2.0.0.6bfe981-4
  * mamba 2.6-4
  * mammut 0.61.71986a4-3
  * mandelbulber2 2.33-1
  * maolan 0.0.5-1
  * marsyas 0.5.0-1
  * master_me 1.3.1-1
  * match-vamp 1.0-2
  * matrixmixer.lv2 0.4.7-2
  * mclk.lv2 0.2.3-1
  * mda-lv2 1.2.10-4
  * melodrumatic 0.1.3-1
  * meters.lv2 0.9.27-1
  * midi-monitor 30072020-2
  * midi-utils 0.0.1-1
  * midi_matrix.lv2 0.30.0-4
  * mididebug.lv2 0.3.4-1
  * midieditor 3.3.2-1
  * midifilter.lv2 0.7.6-1
  * midigen.lv2 0.4.3-1
  * midilooper 0.0.2.1-1
  * midimap.lv2 0.4.4-1
  * midimonster 0.6-2
  * midimsg-lv2 0.0.5.46beb48-2
  * midish 1.4.1-1
  * miditui 0.1.8-1
  * midivisualizer 7.3-1
  * midiwake 1.0.0-1
  * midizap 1.0.0.dc62671-1
  * milkytracker 1.06-2
  * millisecond 0.2.0-1
  * minaton-xt 1.0.0-1
  * miniaudicle 1.5.5.7-2
  * minigbs 1.4.2-1
  * miredu 1.0-2
  * mixtri.lv2 0.4.11-1
  * mod-cabsim-IR-loader 0.0.1-1
  * mod-cv-plugins 0.1.5b17548-1
  * mod-distortion 0.9.e672d5f-2
  * mod-gxpitchshifter 1.0.3-1
  * mod-host 0.10.6.9e17878-1
  * mod-neural-amp 0.1.0dd7c81-1
  * mod-pitchshifter 0.9.efd26e6-3
  * mod-system-plugins 0.1.edd5216-1
  * mod-ui 0.99.8.78cf965-1
  * mod-utilities 0.1.b8a9d45-1
  * modeq 0.4.0-2
  * monique-monosynth 30092025-1
  * moony.lv2 0.40.0-2
  * morgan 1.2.0-2
  * mpk-m2-editor 0.0.1-3
  * mtc-tools 0.2.0-1
  * mtc.lv2 0.2.3-1
  * multi-tap-delay 0.0.1-2
  * multimeter 1.0.0-2
  * mx44 2.0.0-1
  * mxcomp 0.1.0-2
  * mxtune 1.2.0-2
  * nam-juce 0.4.0-2
  * nanoinvaders 0.1-2
  * nanomsg 1.2.2-2
  * nekobee-dssi 0.1.7-24
  * neothesia 0.4.0-1
  * neuralrack 0.3.2-1
  * neuralrecord 0.1.9-1
  * ninjam-client 0.0.1-2
  * ninjam-server 0.0.1-2
  * ninjas2 0.2.0-3
  * nki 0.0.1-1
  * nnls-chroma 1.1-2
  * node-sound 5.4.1-1
  * nodelay.lv2 0.6.3-1
  * noise-suppression-for-voice 1.10-4
  * noiserf 0.7.0-1
  * non-daw 1.3.0-12
  * non-daw-lv2 1.2.0-11.gitd958df04
  * non-mixer-xt 2.0.14-4
  * noteahead 1.8.1-1
  * numcpp 2.4.2-1
  * obxd 2.8-2
  * obxf 1.0.3-2
  * octasine 0.9.1-1
  * octofile 0.3.2-1
  * odin2 2.4.1-5
  * ofa-vamp-plugin 1.0-2
  * onetrick-bboi 1.0.1-1
  * onetrick-chonk 1.0.0-1
  * onetrick-cryptid 1.0.2-1
  * onetrick-keys 1.0.1-1
  * onetrick-simian2 2.0.2-1
  * onetrick-urchin 1.0.2-1
  * onsettrigger.lv2 0.4.3-1
  * openav-luppp 1.1-11
  * openboard 1.7.7-3
  * opl3bankeditor 1.5.1-2
  * opn2bankeditor 1.3.0-2
  * orbit.lv2 0.1.0-4
  * orca 0.1.0.d027a41-3
  * orca 49.5-2
  * orca-lang 0.1.0.d6bf8e2-5
  * orcania 2.3.3-1
  * organ 1.0.4-5
  * osc2midi 0.2.5-1
  * osmid 0.8.0-2
  * ossia-score 3.8.2-3
  * oxefmsynth 1.3.5.fe078ea-3
  * padthv1 1.4.1-4
  * patchance 1.3.2-1
  * patchichi 0.3.0-1
  * patchmatrix 0.26.0-3
  * paulstretch 1.2.4-5
  * paulstretch_cpp 2.1.0-1
  * paulxstretch 1.6.0-2
  * phaserotate.lv2 0.6.8-1
  * phasex 0.14.97-9.20150304git4942467.6
  * piano 1.0.5-3
  * pianobooster 1.0.0-8
  * picoloop 0.77e.240d970-3
  * pipecontrol 0.3.0-1
  * planetccrma-rt-permissions 2012.09.19-1
  * playitslowly 1.0.0-1
  * plebtracker 0.1-3
  * plotmm 0.1.2-56
  * plugdata 0.9.3.2-2
  * pluginval 1.0.4-2
  * plujain-ramp 1.1.3-2
  * plumbing.lv2 0.1.3-1
  * podcastplugins 1.0.0-1
  * polyfilur 0.2.0-1
  * polyphone 2.5.1-4
  * portsmf 0.1-2
  * postfish 19646.svn-2
  * powertabeditor 2.0.22-4
  * prelude 0.0.1-1
  * premake3 3.7-2
  * premake4 4.4beta5-1
  * premake5 5.0.0beta8-1
  * princepedal 1.0-2
  * processing 4.5.3-2
  * projectM-mao 4.1.6-15
  * prom 0.0.1-3
  * proteus 1.2.0-3
  * prototracker 0.0.2-1
  * prototracker-modular 0.0.8-3
  * prototracker-opll 0.0.8-1
  * protracker2 1.87-4
  * protrekkr 1.0.0-4
  * protrekkr2 2.8.2-1
  * psi-plugins-doc 0.0.1-4
  * psindustrializer 0.2.7-1
  * punch 0.0.1-1
  * puredata 0.56.2-4
  * pyin 1.2-2
  * pymarshal 2.2.0-1
  * python-arpeggio 2.0.2-1
  * python-importlib-resources 6.5.2-4
  * python-jack-client 0.5.5-17
  * python-jack-client 0.5.5-17
  * python-json2daisy 0.4.2-1
  * python-soundfile 0.13.1-1
  * python-wstd2daisy 0.5.3-1
  * python2.7 2.7.18-43
  * python3-glcontext 3.0.0-1
  * python3-moderngl 5.12.0-1
  * python3-sounddevice 0.5.5-1
  * python3-soundfile 0.13.1-1
  * qarecord 0.0.1-1
  * qdelay 1.1.2-1
  * qlcplus 5.2.0-1
  * qm-vamp-plugins 1.8.0-2
  * qmidiarp 0.7.4-21
  * qmidicontrol 0.0.1-1
  * qmidiroute 0.4.0.2-1
  * qsampler 0.9.6-3
  * qtractor-mao 1.5.12-2
  * quickjs 2021.03.27-1
  * qutecsound 1.1.3-3
  * r128gain 1:1.0.7-1
  * rack-v1-21kHz 1.0.1-3
  * rack-v1-23volts 1.1.5-3
  * rack-v1-8Mode 1.0.0-3
  * rack-v1-AS 1.0.5-3
  * rack-v1-AaronStatic 1.0.1-3
  * rack-v1-Agave 1.0.0-3
  * rack-v1-Ahornberg 1.6.2-3
  * rack-v1-AlgoritmArte 1.6.2-3
  * rack-v1-Alikins 1.0.1-3
  * rack-v1-AlliewayAudio_Freebies 1.0.2-3
  * rack-v1-AmalgamatedHarmonics 1.0.4-3
  * rack-v1-AnimatedCircuits 1.0.0-3
  * rack-v1-AriaSalvatrice 1.8.1-3
  * rack-v1-Atelier 1.0.5-3
  * rack-v1-AudibleInstruments 1.5.0-4
  * rack-v1-AuntyLangtonsFree 1.0.1-3
  * rack-v1-AuraAudio 1.0.2-3
  * rack-v1-Axioma 1.1.0-3
  * rack-v1-Bark 1.2.5-3
  * rack-v1-Befaco 1.2.0-3
  * rack-v1-Bidoo 1.1.39-3
  * rack-v1-Bogaudio 1.1.38-3
  * rack-v1-CYC 1.0.0-3
  * rack-v1-CatroBlanco 1.0.0-3
  * rack-v1-CatroModulo 1.0.3-3
  * rack-v1-CharredDesert 1.3.1-3
  * rack-v1-Chiptuner 1.0.0-3
  * rack-v1-ChordController 1.0.0-3
  * rack-v1-ChortlingHamsterModules 1.1.2.2-3
  * rack-v1-ChowDSP 1.4.1-3
  * rack-v1-Circlefade 1.0.1-3
  * rack-v1-Comfortzone 1.0.0-3
  * rack-v1-CountModula 1.16.0-3
  * rack-v1-DHE-Modules 1.5.1-3
  * rack-v1-DelexanderVol1 1.0.3-3
  * rack-v1-Dintree-Virtual 1.0.14-3
  * rack-v1-DrumKit 1.1.4-3
  * rack-v1-EH_modules 1.0.5-3
  * rack-v1-ESeries 1.0.2-3
  * rack-v1-Edge 1.0.2-3
  * rack-v1-ExpertSleepers-Encoders 1.1.0-3
  * rack-v1-Extratone 1.3.2-3
  * rack-v1-FehlerFabrik-Suite 1.1.2-3
  * rack-v1-FrankBuss 1.1.0-3
  * rack-v1-FreeSurface 1.2.2-3
  * rack-v1-FrozenWasteland 1.21.3-3
  * rack-v1-Fundamental 1.4.0-6
  * rack-v1-Geodesics 1.2.0-3
  * rack-v1-GlueTheGiant 1.1.3-3
  * rack-v1-GoodSheperd 1.1.0-3
  * rack-v1-GrandeModular 1.9.1-3
  * rack-v1-HamptonHarmonics 1.4.0-3
  * rack-v1-HetrickCV 1.1.0-3
  * rack-v1-HolonicSystems-Free 1.0.7-3
  * rack-v1-ILovePerlin 1.0.0-3
  * rack-v1-IggyLabsModules 1.1.2-3
  * rack-v1-ImpromptuModular 1.1.12-3
  * rack-v1-Interrobang 1.0.2-3
  * rack-v1-JE 1.0.0-3
  * rack-v1-JLmod 1.0.0-3
  * rack-v1-JW-Modules 1.0.30-3
  * rack-v1-KRTPluginA 1.25.25-3
  * rack-v1-KarateSnoopy 1.0.0-3
  * rack-v1-KautenjaDSP-PotatoChips 1.11.0-3
  * rack-v1-KautenjaDSP-RackNES 1.4.2-3
  * rack-v1-Koralfx-Modules 1.0.2-3
  * rack-v1-Kosmodules-Free 1.0.1-3
  * rack-v1-LOGinstruments 1.0.1-3
  * rack-v1-LabSeven 1.0.0-3
  * rack-v1-LifeFormModular 1.1-3
  * rack-v1-LilacLoop 1.0.3-3
  * rack-v1-LittleUtils 1.0.3-3
  * rack-v1-LomasModules 1.0.9-3
  * rack-v1-LunettaModula 1.2.1-3
  * rack-v1-LyraeModules 1.0.2-3
  * rack-v1-ML_modules 1.1.4-3
  * rack-v1-MSM 1.0.0-3
  * rack-v1-Mantra 1.0.1-3
  * rack-v1-MicMusic 1.0.0-3
  * rack-v1-MindMeldModular 1.1.14-3
  * rack-v1-MockbaModular 1.2.1-3
  * rack-v1-ModularFungi 1.1.4-3
  * rack-v1-Mog 1.1.1-3
  * rack-v1-Mojo 1.0.0-3
  * rack-v1-MosquitoLabs 1.1.1-3
  * rack-v1-MpSeries 1.0.2-3
  * rack-v1-MrLumps 1.0.0-3
  * rack-v1-MyLittleTools 1.0.3-3
  * rack-v1-NEXSwitches 1.1.1-3
  * rack-v1-NocturnalEncoder 1.0.0-3
  * rack-v1-Nohmad 1.0.0-3
  * rack-v1-NonLinearInstruments 1.0.0-3
  * rack-v1-NonlinearCircuits 1.4.1-3
  * rack-v1-NoraCodes 1.2.2-3
  * rack-v1-Nozoid 1.1.9-3
  * rack-v1-ODDSound_MTS_ESP 1.0.1-3
  * rack-v1-OSCelot 1.0.2-3
  * rack-v1-Ohmer 1.1.6-3
  * rack-v1-OrangeLine 1.3.8-3
  * rack-v1-PS-PurrSoftware 1.0.11-3
  * rack-v1-ParableInstruments 1.0.0-3
  * rack-v1-PdArray 1.0.6-3
  * rack-v1-Plurm 1.2.0-3
  * rack-v1-Prism 1.2.0-3
  * rack-v1-QuantalAudio 1.0.0-3
  * rack-v1-Qwelk 1.0.0-3
  * rack-v1-RJModules 1.7.2-3
  * rack-v1-RPJ 1.0.4-3
  * rack-v1-RacketScience 1.1.0-3
  * rack-v1-RareBreeds_Orbits 1.2.0-3
  * rack-v1-ReTunesFree 1.0.0-3
  * rack-v1-SA-Seasons 1.0.0-3
  * rack-v1-SLM 1.1.0-3
  * rack-v1-Sckitam 1.0.5-3
  * rack-v1-Sculpt-O-Sound 1.1.0-3
  * rack-v1-Sha-Bang-Modules 1.3.6-3
  * rack-v1-SignalFlux 1.1.0-3
  * rack-v1-SkJack 1.0.0-3
  * rack-v1-Skylights 1.0.2-3
  * rack-v1-SonusModular 1.4.0-3
  * rack-v1-Southpole 0.6.0-3
  * rack-v1-Stalys 1.4.2-3
  * rack-v1-Starling_Via 1.0.1-3
  * rack-v1-Stoermelder-P1 1.10.0-3
  * rack-v1-StudioSixPlusOne 1.3-3
  * rack-v1-SubmarineFree 1.1.10-3
  * rack-v1-SurgeRack 1.7.1.2-3
  * rack-v1-SynthKit 1.0.1-3
  * rack-v1-TercerBrazo 1.0.3-3
  * rack-v1-TinyTricks 1.5.0-3
  * rack-v1-Tonecarver 1.0.4-3
  * rack-v1-TriggerFish-Elements 1.0.1-3
  * rack-v1-Truly 1.0.2-3
  * rack-v1-VCV-Recorder 1.1.0-3
  * rack-v1-VO 1.0.0-3
  * rack-v1-Valley 1.1.7-3
  * rack-v1-WeldSplatter 1.0.2-3
  * rack-v1-WhatTheRack 1.1.1-3
  * rack-v1-WrongPeople 1.0.1-3
  * rack-v1-ZZC 1.1.3-3
  * rack-v1-ZetaCarinae 1.1.18-3
  * rack-v1-alto777_LFSR 1.0.0-3
  * rack-v1-aridacity 1.0.1-3
  * rack-v1-az 1.1.1-3
  * rack-v1-captvolt 1.0.1-3
  * rack-v1-cf 1.1.1-3
  * rack-v1-computerscare 1.4.3-3
  * rack-v1-cvly 1.0.4-3
  * rack-v1-dBiz 1.1.2-3
  * rack-v1-forsitan 1.4.1-3
  * rack-v1-huaba 1.1.0-3
  * rack-v1-kocmoc 1.3.3-3
  * rack-v1-luckyxxl 1.0.0-3
  * rack-v1-mental 0.6.3-3
  * rack-v1-mmmodules 1.0.0-3
  * rack-v1-moDllz 1.1.7-3
  * rack-v1-modular80 1.0.3-3
  * rack-v1-mscHack 1.0.2-3
  * rack-v1-noobhour 1.0.3-3
  * rack-v1-pfzzz 1.1.0-3
  * rack-v1-rackwindows 1.1.2-3
  * rack-v1-rchoices 1.0.0-3
  * rack-v1-rcm 1.1.0-3
  * rack-v1-repelzen 1.1.0-3
  * rack-v1-s-ol 1.0.0-3
  * rack-v1-sb-StochKit 1.0.0-3
  * rack-v1-scanner-darkly-collection-one 1.0.1-3
  * rack-v1-squinkylabs-plug1 1.0.23-3
  * rack-v1-stocaudio 1.0.1-3
  * rack-v1-trowaSoft 1.0.3-3
  * rack-v1-unless_modules 1.1.1-3
  * rack-v1-vitamin 1.0.1-3
  * rack-v1-voxglitch 1.34.1-3
  * rack-v1-wiqid-anomalies 1.1.0-3
  * rack-v2-21kHz 2.0.1-1
  * rack-v2-3HR 2.2.0-1
  * rack-v2-8Mode 2.0.0-1
  * rack-v2-AS 2.0.6-1
  * rack-v2-ASK 2.0.1-1
  * rack-v2-AaronKarp-EarthTones 2.0.1-1
  * rack-v2-AaronStatic 2.0.1-2
  * rack-v2-AetrionModular 2.1.0-1
  * rack-v2-Agave 1.0.0-1
  * rack-v2-Ahornberg 2.3.4-2
  * rack-v2-Airwin2Rack 2.13.0-2
  * rack-v2-AlgoritmArte 2.0.0-1
  * rack-v2-Alikins 2.0.1-1
  * rack-v2-AlliewayAudio_Freebies 2.0.7-2
  * rack-v2-AlteredStateMachines 2.0.0-2
  * rack-v2-AmalgamatedHarmonics 2.0.1-1
  * rack-v2-AmbushedCat 2.0.0-2
  * rack-v2-AnimatedCircuits 2.2.0-1
  * rack-v2-Animatek 2.3.1-2
  * rack-v2-ArableInstruments 1.0.0-1
  * rack-v2-ArhythmeticUnits-Fourier 2.1.1-2
  * rack-v2-Atelier 2.0.2-1
  * rack-v2-AudibleInstruments 2.0.13-1
  * rack-v2-AuntyLangtonsFree 2.0.1-2
  * rack-v2-AuraAudio 2.0.0-1
  * rack-v2-Autinn 2.6.32-2
  * rack-v2-Axioma 2.0.0-1
  * rack-v2-BGal256 2.0.3-2
  * rack-v2-BaconMusic 2.7.0-2
  * rack-v2-Bark 2.3.1-1
  * rack-v2-Bastl 2.0.0-1
  * rack-v2-Befaco 2.9.1-2
  * rack-v2-Biset 2.0.14-2
  * rack-v2-BlackNoiseModular 2.0.2-2
  * rack-v2-BlushAudio 2.2.0-1
  * rack-v2-Bogaudio 2.6.46-2
  * rack-v2-C1-ChannelStrip 2.1.1-2
  * rack-v2-CVfunk 2.0.40-2
  * rack-v2-CYC 1.0.0-1
  * rack-v2-Calvario 2.3.1-2
  * rack-v2-CatroBlanco 1.0.0-1
  * rack-v2-CatroModulo 2.0.0-1
  * rack-v2-CavianSequencer 2.0.0-2
  * rack-v2-Cella 2.9.0-2
  * rack-v2-CharredDesert 2.0.0-1
  * rack-v2-ChemicalElements 2.0.0-2
  * rack-v2-Chinenual-VCV 2.7.5-2
  * rack-v2-Chiptuner 2.0.0-2
  * rack-v2-ChordController 1.0.0-1
  * rack-v2-ChortlingHamsterModules 2.0.0-1
  * rack-v2-Circlefade 1.0.1-1
  * rack-v2-Clonotribe 2.2.0-2
  * rack-v2-Coffee 2.4.1-1
  * rack-v2-Comfortzone 2.1.0-1
  * rack-v2-CosineKitty-Sapphire 2.6.003-2
  * rack-v2-CountModula 2.5.0-2
  * rack-v2-CuteFoxModules 2.0.1-2
  * rack-v2-CuteLab 2.1.0-2
  * rack-v2-DHE-Modules 2.0.3-1
  * rack-v2-DanTSynth 2.0.1-2
  * rack-v2-Digital-Apothecary 2.0.5-2
  * rack-v2-DigitalAtavism 2.0.0-2
  * rack-v2-Dintree-Virtual 2.0.17-1
  * rack-v2-DivergentWaves 2.0.0-1
  * rack-v2-DrumKit 2.0.1-2
  * rack-v2-EH_modules 2.0.5-1
  * rack-v2-ESeries 2.0.2-1
  * rack-v2-Edge 1.0.2-1
  * rack-v2-EnigmaCurry 2.0.7-1
  * rack-v2-EucQuant 2.0.0-1
  * rack-v2-ExpertSleepers-Encoders 2.1.0-1
  * rack-v2-Extratone 2.0.0-1
  * rack-v2-FartSynthson 2.0.0-2
  * rack-v2-FehlerFabrik-Suite 2.1.0-2
  * rack-v2-FrankBuss 2.0.0-1
  * rack-v2-FreeSurface 2.1.4-2
  * rack-v2-FrozenWasteland 2.1.2-2
  * rack-v2-Fundamental 2.6.4-3
  * rack-v2-GP 2.1.0-2
  * rack-v2-Gemini 2.0.1-2
  * rack-v2-Geodesics 2.4.0-2
  * rack-v2-GlueTheGiant 2.0.2-2
  * rack-v2-GoodSheperd 2.0.0-1
  * rack-v2-GrandeModular 2.8.0-2
  * rack-v2-HamptonHarmonics 2.0.2-1
  * rack-v2-HardSeqs 2.0.0-2
  * rack-v2-HarmonicAnomalies 2.0.2-2
  * rack-v2-HawthornLabs 2.0.2-2
  * rack-v2-HetrickCV 2.5.4-2
  * rack-v2-HolonicSystems-Free 2.0.7-1
  * rack-v2-HoyerHoppes 2.0.1-2
  * rack-v2-Hutara 2.0.0-2
  * rack-v2-IggyLabsModules 2.0.0-1
  * rack-v2-ImpromptuModular 2.5.0-2
  * rack-v2-InfrasonicAudio 2.0.1-1
  * rack-v2-Interrobang 2.0.1-1
  * rack-v2-JE 1.0.0-1
  * rack-v2-JLmod 1.0.0-1
  * rack-v2-JW-Modules 2.0.31-2
  * rack-v2-JulioChaos 2.1.0-2
  * rack-v2-KRTPluginA 2.26.31-1
  * rack-v2-KarateSnoopy 1.0.0-1
  * rack-v2-KautenjaDSP-PotatoChips 2.0.0-1
  * rack-v2-KautenjaDSP-RackNES 2.0.0-1
  * rack-v2-Kilpatrick-Toolbox 2.0.3-1
  * rack-v2-Kosmodules-Free 1.0.1-1
  * rack-v2-LOGinstruments 2.0.4-1
  * rack-v2-LabSeven 1.0.0-1
  * rack-v2-LempModules 2.0.0-2
  * rack-v2-Leviathan 2.1.3-2
  * rack-v2-Leviathan 2.1.3-2
  * rack-v2-LifeFormModular 2.0-1
  * rack-v2-LilacLoop 2.1.6-2
  * rack-v2-LilacModules 2.0.3-2
  * rack-v2-LittleUtils 2.1.0-1
  * rack-v2-LogicalAudio 2.0.1-2
  * rack-v2-LomasModules 2.0.0-1
  * rack-v2-LoudNumbers 2.0.4-1
  * rack-v2-LunettaModula 2.1.0-1
  * rack-v2-LydD-Modules 2.0.20-2
  * rack-v2-LyraeModules 2.0.5-2
  * rack-v2-MADZINE 2.3.0-2
  * rack-v2-ML_modules 2.0.3-2
  * rack-v2-MML 2.1.0-2
  * rack-v2-MSM 2.0.3-1
  * rack-v2-MUS-X 2.1.0-2
  * rack-v2-Mantra 1.0.1-1
  * rack-v2-MicMusic 2.0.0-1
  * rack-v2-MindMeldModular 2.5.0-2
  * rack-v2-Minilab3 2.0.1-2
  * rack-v2-MockbaModular 2.0.1-2
  * rack-v2-Moffenzeef 2.5.0-2
  * rack-v2-Mojo 2.0.0-1
  * rack-v2-MosquitoLabs 1.1.1-1
  * rack-v2-MrLumps 2.0.0-1
  * rack-v2-Myth 2.0.1-1
  * rack-v2-NEXSwitches 1.1.1-1
  * rack-v2-NLS 2.1.6.0-2
  * rack-v2-NOI 2.0.9-2
  * rack-v2-NocturnalEncoder 2.0.0-1
  * rack-v2-Nohmad 1.0.0-1
  * rack-v2-Noise86 2.1.0-2
  * rack-v2-NonLinearInstruments 2.0.0-2
  * rack-v2-NonlinearCircuits 2.4.0-2
  * rack-v2-NoraCodes 1.2.2-1
  * rack-v2-Nozoid 2.1.3-1
  * rack-v2-NullSet 2.0.0-2
  * rack-v2-ODDSound_MTS_ESP 2.0.5-2
  * rack-v2-OSCelot 2.0.0-1
  * rack-v2-Ohmer 2.6.12-2
  * rack-v2-OkaySynthesizer 2.0.1-2
  * rack-v2-Ondas 2.1.0-2
  * rack-v2-OrangeLine 2.4.12-2
  * rack-v2-OuroborosModules 2.1.2-2
  * rack-v2-PS-PurrSoftware 2.0.35-2
  * rack-v2-ParableInstruments 1.0.0-1
  * rack-v2-PatchableDevices 2.0.0-2
  * rack-v2-PathSet 2.5.0-1
  * rack-v2-PdArray 2.1.1-2
  * rack-v2-PhoturiElectronics 2.1.0-1
  * rack-v2-PinkTrombone 2.0.2-1
  * rack-v2-PitchGrid 2.2.0-2
  * rack-v2-Plurm 2.0.1-1
  * rack-v2-Prism 2.3.4-1
  * rack-v2-QuantalAudio 2.2.2-2
  * rack-v2-QuestionableDinner 2.0.7-2
  * rack-v2-Qwelk 1.0.0-1
  * rack-v2-RPJ 2.2.4-2
  * rack-v2-RSBATechModules 2.1.9-2
  * rack-v2-RareBreeds_Orbits 2.0.4-2
  * rack-v2-RebelTech 2.0.1-1
  * rack-v2-RestocK 2.1.0-2
  * rack-v2-RexAudio 2.0.0-2
  * rack-v2-Rigatoni 2.2.0-2
  * rack-v2-SA-Seasons 1.0.0-1
  * rack-v2-SIM 2.1.2-2
  * rack-v2-SLM 1.1.0-1
  * rack-v2-SS-Modules 2.0.0-2
  * rack-v2-SSE 2.0.2-2
  * rack-v2-SanguineMonsters 2.4.0-2
  * rack-v2-SanguineMutants 2.6.8-2
  * rack-v2-SchlappiEngineering 2.0.0-2
  * rack-v2-Sckitam 2.0.1-1
  * rack-v2-Sculpt-O-Sound 2.1.0-1
  * rack-v2-SeasideModular 2.5.2-2
  * rack-v2-SequelSequencers 2.4.1-2
  * rack-v2-Sha-Bang-Modules 2.2.2-2
  * rack-v2-SickoCV 2.7.8-2
  * rack-v2-SignalFlux 1.1.0-1
  * rack-v2-SignalFunctionSet 2.2.0-2
  * rack-v2-SignalFunctionSet 2.2.0-2
  * rack-v2-SillySounds 2.0.0-1
  * rack-v2-Skylander 2.1.0-1
  * rack-v2-Skylights 1.0.2-1
  * rack-v2-SmarTAZZStudio-Free 2.4.1-2
  * rack-v2-SonusModular 2.1.1-2
  * rack-v2-Sparkette 2.8.1-2
  * rack-v2-Stalys 1.4.2-1
  * rack-v2-Starling_Via 2.0.1-1
  * rack-v2-StochasticTelegraph 2.0.25-2
  * rack-v2-Stoermelder-P1 2.2.0-2
  * rack-v2-Stoermelder-P1 2.3.0-2
  * rack-v2-StudioSixPlusOne 2.1.00-1
  * rack-v2-Sulamith 2.3.2-2
  * rack-v2-SunsetSignals 1.0.0-1
  * rack-v2-SurgeRack 2.1.7.2-2
  * rack-v2-SurgeXTRack 2.2.9.0-2
  * rack-v2-SynthKit 2.0.1-1
  * rack-v2-TMT 2.2.0-2
  * rack-v2-TeknoLogical 2.0.3-2
  * rack-v2-TercerBrazo 1.0.3-1
  * rack-v2-TextDisplay 2.0.0-2
  * rack-v2-TheAllElectricSmartGrid 2.1.0-2
  * rack-v2-TinyTricks 2.5.4-2
  * rack-v2-Tonecarver 2.0.0-1
  * rack-v2-TriggerFish-Elements 2.0.0-2
  * rack-v2-Truly 1.0.2-1
  * rack-v2-TwinSlide 2.1.6-2
  * rack-v2-Tyche 2.1.5-2
  * rack-v2-TyrannosaurusRu 2.1.0-1
  * rack-v2-Valley 2.4.5-2
  * rack-v2-VectorModular 2.0.0-2
  * rack-v2-Venom 2.14.5-2
  * rack-v2-VsWorld 2.1.4-2
  * rack-v2-WavsynModular 2.2.0-2
  * rack-v2-WeldSplatter 1.0.2-1
  * rack-v2-WhatTheRack 2.0.3-1
  * rack-v2-WordGenerator 2.0.0-2
  * rack-v2-Wygonium 2.0.4-2
  * rack-v2-Yokai_Holiday 2.0.0.8-2
  * rack-v2-ZZC 2.1.2-2
  * rack-v2-ZetaCarinae 2.0.4-1
  * rack-v2-acModules 2.0.7-2
  * rack-v2-alefsbits 2.5.63-2
  * rack-v2-alto777_LFSR 2.0.0-1
  * rack-v2-aridacity 2.1.0-2
  * rack-v2-az 2.0.1-1
  * rack-v2-camouflage 2.4.0-2
  * rack-v2-captvolt 2.1.0-2
  * rack-v2-cf 2.0.2-1
  * rack-v2-computerscare 2.1.11-2
  * rack-v2-cvly 2.0.1-1
  * rack-v2-dBiz 2.1-1
  * rack-v2-dawnbree 2.0.0-2
  * rack-v2-dbRackFormulaOne 2.0.2-2
  * rack-v2-dbRackModules 2.5.0-2
  * rack-v2-dbRackSequencer 2.6.3-2
  * rack-v2-eightfold 2.0.1-2
  * rack-v2-forsitan 2.2.0-2
  * rack-v2-fruitsofkarma 2.0.10-2
  * rack-v2-gwrthiant 2.0.2-2
  * rack-v2-h4n4-modules 2.3.0-2
  * rack-v2-htLocal 2.0.0-1
  * rack-v2-huaba 1.1.0-1
  * rack-v2-kathode 2.0.0-2
  * rack-v2-kocmoc 2.0.8-2
  * rack-v2-matrix-sequencer 2.0.0-2
  * rack-v2-minimal-friction 2.1.0-2
  * rack-v2-mmmodules 2.0.6-1
  * rack-v2-moDllz 2.1.2-1
  * rack-v2-modular80 2.0.3-2
  * rack-v2-noobhour 2.0.0-1
  * rack-v2-not-things 2.0.5-2
  * rack-v2-nullpath 2.0.1-2
  * rack-v2-pachde-CHEM 2.0.3-2
  * rack-v2-pachde-hc-one 2.0.1-2
  * rack-v2-pachde-one 2.5.0-2
  * rack-v2-patina 2.0.1-2
  * rack-v2-pfzzz 1.1.0-1
  * rack-v2-questionablemodules 2.1.14-2
  * rack-v2-rackwindows 1.1.2-1
  * rack-v2-rchoices 2.0.0-1
  * rack-v2-rcm 2.0.0-1
  * rack-v2-repelzen 2.0.0-1
  * rack-v2-s-ol 1.0.0-1
  * rack-v2-sb-StochKit 1.0.0-1
  * rack-v2-scanner-darkly-collection-one 2.0.4-1
  * rack-v2-silver-Visions 2.1.1-2
  * rack-v2-skjack 0.6.8-2
  * rack-v2-sn 2.0.0-2
  * rack-v2-squinktronix-plug1 2.2.7-2
  * rack-v2-stocaudio 2.0.1-1
  * rack-v2-tapestry 2.0.0-2
  * rack-v2-thereelpeet-seq 2.0.0-2
  * rack-v2-trowaSoft 2.0.9-2
  * rack-v2-unless_modules 2.2.7-2
  * rack-v2-vanTies 2.7.0-2
  * rack-v2-vitamin 2.0.1-1
  * rack-v2-voxglitch 2.41.1-2
  * rack-v2-wildergarden 2.1.0-2
  * rack-v2-wintoid 2.0.1-2
  * rack-v2-wiqid-anomalies 2.0.0-1
  * radiance 0.7.1-1
  * radium-compressor 0.5.1-20
  * raffosynth 0.1.0-1
  * rakarrack-plus 1.4.1-4
  * ratatouille 0.9.11-1
  * raysession 0.17.4-5
  * rccomp 0.9-1
  * rcverb 1.0-2
  * realTimeConfigQuickScan 0-5.20190803git4b482db
  * receivemidi 1.4.4-3
  * redrose 0.6.10-2
  * reevr 1.4.0-2
  * rejj 1.2.0-1
  * remid 0.3-1
  * repitch.lv2 0.2.3-1
  * resonarium 1.0.0-2
  * retuner 1.1.0-1
  * rezound 0.13.1.4d2e1d0-5
  * ripplerx 1.5.18-1
  * rivendell 4.4.1-1
  * rkrlv2 0.0.1.7edcb4e-4
  * roboverb 1.1.0-1
  * roomreverb 1.4.1-2
  * rosegarden4 25.12-4
  * rotor 1.0.0-2
  * rp2a03 0.0.1-1
  * rt 5.0.7-4
  * rt-tests 2.9-1
  * rt_lpc 1.0-1
  * rt_pvc 1.0.0-1
  * ryukau 0.0.1.e5eee4c3-4
  * samplebrain 0.18.5-1
  * samplecat 0.3.4-1
  * samplehive 0.8.4-1
  * saugns 0.5.6b-1
  * scarlett-mixer 0.1.0-1
  * schismtracker 20251014-1
  * scrollscope 1.4.3-1
  * segmentino 1.1-3
  * sendmidi 1.3.1-3
  * sendmixer 0.2.0-1
  * seq192 1.8.2-1
  * seq24 0.9.3-8
  * seq42 2.2.1-1
  * seq66 0.99.22-1
  * sequencer64 0.97.1-4
  * sfArkLib 2.24.e558feb-2
  * sfarkxtc 0.1.cf9f324-2
  * sfizz 1.2.3-4
  * sfizz-ui 1.2.3-1
  * sftools 1.0.0-1
  * sfxr 1.2.1-22
  * sfxr-qt 1.5.1-1
  * sg-323 1.1.1-2
  * sherlock.lv2 0.28.0-3
  * shiro 0.1-1
  * showmidi 1.0.1-1
  * showq 0.0.1-1
  * shuriken 0.5.2-2
  * si-plugins 0.3.0-1
  * sickbeatbetty 1.0.3-2
  * signalview 0.0.1-1
  * silvet 1.1-2
  * sirial 1.1.2-1
  * sisco.lv2 0.9.11-1
  * six-sines 1.1.0-3
  * slv2 0.6.6-35
  * smallmuffin 0.2.0-1
  * smartamp 1.3-3
  * smartamppro 1.0-3
  * smartguitarpedal 1.5-2
  * snd 26.1-4
  * sndpeek 1.41-2
  * snibbetracker 1.1.1-1
  * solfege 3.23.5pre2-11
  * solid-arp 0.3.0-2
  * solid-utility 1.0.0-2
  * sound2light 0.0.3.1.0.2-2
  * soundboard 0.0.1-1
  * soundscaperenderer 0.6.0-1
  * sparta 1.8.2-4
  * specmatch 0.10.0-1
  * spectacle-analyzer 2.0-2
  * spectmorph 0.6.1-3
  * spectra.lv2 0.6.6-1
  * spectralshift 0.1.1-1
  * splash 0.12.0-1
  * springs 0.2.1-1
  * stargate 24.02.2-1
  * stegosaurus 0.0.1-1
  * stepseq.lv2 0.6.15-1
  * stereocrossdelay 0.2.0-2
  * stereoroute.lv2 0.1.0-1
  * stochas 1.3.13-5
  * stompbox 0.2.1-1
  * stompboxui 0.2.0-1
  * stomptuner 0.5-1
  * stone-phaser 0.1.2-2
  * stretcher 0.0.1-1
  * stretchplayer 0.0.1.5e807a8-1
  * string-machine 0.1-1
  * structure-synth 1.5.0-2
  * subhoofer 2.2.3-1
  * suboctb 0.2.0-1
  * supercollider 3.14.1-6
  * supercollider-sc3-plugins 3.13.0-5
  * surge-xt 1.3.4-3
  * swami 2.2.2-25
  * swh-lv2 0.9.810b427-2
  * sympathetic-string-resonator 0.1-1
  * synthpod 0.1.2-4
  * tamgamp 0.0.1-1
  * tap-lv2 0.9.cab6e0d-3
  * tascar 0.236.1-1
  * tek 0.2.2-1
  * tenacity 1.3.4-1
  * terrain 1.2.2-2
  * testsignal.lv2 0.7.0-1
  * tetraproc 0.10.0-2
  * thekissofshame 1.0.2-2
  * three-osc 0.2.0-1
  * tiatracker 0.1-1
  * time12 1.2.3-2
  * timemachine 0.3.4-6
  * tipic 1.0-2
  * toccata 0.0.1-1
  * tracker.lv2 0.1.0-1
  * trackerboy 0.6.6-1
  * traverso 0.49.6-5
  * ts-m1n3 1.2-2
  * tsunami 2024.10-2
  * tuna.lv2 0.6.7-1
  * tuneb 0.2.2-1
  * tuning-difference 1.0-2
  * tutka 1.1.3-1
  * tuxguitar 2.0.1-16
  * ua-vamp-plugins 2.0-2
  * uhhyouplugins 0.69.0-1
  * ulfius 2.7.15-1
  * ultranova4linux 0.0.25b76aa-4
  * unplugred 0.0.1-1
  * uprising 0.0.1-1
  * valentine 1.0.1-2
  * vamp-aubio-plugins 0.5.1-2
  * vamp-simple-cepstrum 1.0-2
  * vamp-tempogram 1.0-2
  * vaporizer2 3.5.0-3
  * virtual-midi-controller 0.0.1-1
  * virtual-playing-orchestra 3.2.4-1
  * vmpc 0.9.3-1
  * voc 1.1.2-3
  * vocodersynth 0.0.1-1
  * vocproc 0.2.1-1
  * vopa-lv2 1.0.0-2
  * vst3-guitarix 0.5-1
  * vst3sdk 3.8.0-1
  * vswell 0.3.0-1
  * wavbreaker 0.16-9
  * wavefile 1.6.3-1
  * wavegain 1.3.2-1
  * wavetable 1.0.27-2
  * waxman 0.1.0-1
  * whysynth-dssi 20120903-12
  * wild-blossom-plugins 0.0.1-2
  * wineasio 1.3.0-2.fc43
  * wstd-3q 1.1.1-1
  * wstd-crshr 1.1.1-1
  * wstd-dl3y 1.1.1-1
  * wstd-dlay 1.1.1-1
  * wstd-eq 1.1.1-1
  * wstd-fl3ngr 1.1.1-1
  * wstd-flangr 1.1.1-1
  * wstd-fldr 1.1.1-1
  * wstd-m3nglr 1.1.1-1
  * wstd-manglr 1.2.1-1
  * wstd-smthr 1.1.1-1
  * xdarkterror 0.0.1-1
  * xenos 1.0.1-2
  * xfade.lv2 0.3.5-1
  * xjadeo 0.8.15-5
  * xkeyboard 0.0.1-1
  * xmixer 0.0.1-1
  * xmonk 0.4.0-1
  * xpolymonk 0.6.0-1
  * xruncounter 0.1-2
  * xsynth-dssi 0.9.4-24
  * xtinyterror 0.0.1-1
  * xtuner 1.0-1
  * xuidesigner 1.1-2
  * yabridge 5.1.1-7
  * yaml-cpp03 0.9.0-15
  * yass 0.1.0-1
  * yder 1.4.20-1
  * yder 1.4.20-1
  * ykchorus 0.2.4-1
  * ysfx 0.0.45-2
  * ysfx-chokehold 1.8.3-1
  * ysfx-geraintluff 0.0.1-3
  * ysfx-jesusonic 0.991-1
  * ysfx-joepvanlier 0.2.0-2
  * ysfx-lms 2.0-2
  * ysfx-reateam 0.0.1-1
  * ysfx-rejj 1.2.0-2
  * ysfx-sonic-anomaly 0.0.1-1
  * ysfx-tilr 0.0.1-1
  * ysfx-tukan-studio 0.0.1-1
  * zam-mao-plugins 4.4-4
  * zconvo.lv2 0.7.2-1
  * zita-ajbridge 0.8.4-1
  * zita-bls1 0.4.0-1
  * zita-dc1 0.3.3-1
  * zita-dpl1 0.3.3-1
  * zita-eq1 0.3.4-1
  * zita-lrx 0.1.2-1
  * zita-mu1 0.3.3-1
  * zita-njbridge 0.4.8-1
  * zix 0.8.0-2
  * zl-compressor 0.1.1-1
  * zl-ecomp 0.2.3-1
  * zl-equalizer 1.1.0-2
  * zl-inflator 0.3.0-1
  * zl-lmakeup 0.2.7-1
  * zl-lmatch 0.2.4-1
  * zl-warm 0.2.1-1
  * zmann 0.0.1-1
  * zplugins 0.2.7-1
  * zrythm 1.9.9-3
  * ztoolkit 0.1.2-1
  * zynayumi 0.0.1-1
  * zynthian-data 1.0.0.9cccef5-3
  * zytrax 0.9.0.97b79d1-3

### News for february 2026

* new packages
  * crushfuzz 0.1.5-1
  * letsdist 0.1.5-1
  * luma 0.0.1-1
  * smallmuffin 0.1.5-1

* updated packages
  * BespokeSynth-weekly 1.3.10-15
  * actuate 1.4.3-1
  * airwindows 0.0.1-106
  * bipscript 0.23-1
  * bipscript-ide 0.23-1
  * cardinal 26.02-2
  * chataigne 1.10.1-1
  * cstop 2.0.0-1
  * drumcraker 1.3.0-1
  * elektroid 3.3.2-1
  * element 1.0.0-1
  * fasttracker2 2.05-3
  * gearmulator 2.1.4-1
  * grandorgue 3.17.1.0-7
  * jacktrip 2.7.2-2
  * kernel-rt-tests 2.10-2
  * kholorsstation 1.26.2-1
  * lmms-mao-weekly 1.2.99-32
  * lms 0.0.1-1
  * loopino 0.9.6-2
  * luna-co-software 0.0.1-5
  * midish 1.4.1-1
  * minaton-xt 1.0.0-1
  * neothesia 0.4.0-1
  * non-mixer-xt 2.0.13-4
  * noteahead 1.7.1-1
  * openboard 1.7.6-3
  * ossia-score 3.8.0-1
  * padthv1 1.4.0-4
  * patchance 1.3.1-1
  * plugdata 0.9.3.1-2
  * pluginval 1.0.4-2
  * qdelay 1.1.0-1
  * qlcplus 5.2.0-1
  * rack-v2-Autinn 2.6.30-2
  * rack-v2-CavianSequencer 2.0.0-2
  * rack-v2-FehlerFabrik-Suite 2.1.0-2
  * rack-v2-GP 2.1.0-2
  * rack-v2-JW-Modules 2.0.31-2
  * rack-v2-Moffenzeef 2.5.0-2
  * rack-v2-ODDSound_MTS_ESP 2.0.5-2
  * rack-v2-Sulamith 2.3.2-2
  * rack-v2-TeknoLogical 2.0.3-2
  * rack-v2-ZZC 2.1.2-2
  * rack-v2-modular80 2.0.2-2
  * rack-v2-pachde-CHEM 2.0.3-2
  * rack-v2-pachde-one 2.5.0-2
  * rack-v2-tapestry 2.0.0-2
  * rack-v2-vanTies 2.7.0-2
  * raysession 0.17.3-4
  * redrose 0.6.10-2
  * seq42 2.2.0-1
  * sg-323 1.1.1-2
  * snd 26.1-4
  * stompbox 0.2.0-1
  * stompboxui 0.2.0-1
  * tascar 0.236.0-1
  * vmpc 0.9.2-1
  * xruncounter 0.1-2
  * ysfx 0.0.44-2
  * ysfx-chokehold 1.8.3-1
  * ysfx-geraintluff 0.0.1-3
  * ysfx-jesusonic 0.991-1
  * ysfx-joepvanlier 0.2.0-2
  * ysfx-lms 2.0-2
  * ysfx-reateam 0.0.1-1
  * ysfx-rejj 1.2.0-2
  * ysfx-sonic-anomaly 0.0.1-1
  * ysfx-tilr 0.0.1-1
  * ysfx-tukan-studio 0.0.1-1

### News for january 2026

* new packages
  * cacophony-0:0.2.7-1
  * midish-0:1.4.1-1
  * miditui-0:0.1.8-1
  * noiserf-0:0.7.0-1
  * pluginval-0:1.0.4-2
  * qdelay-0:1.0.8-1
  * spectralshift-0:0.1.1-1

* updated packages
  * SN76489-0:1.1.2-4
  * SocaLabs-plugins-0:20260213-6
  * cardinal-0:26.01-2
  * chuck-0:1.5.5.7-2
  * cloudreverb-0:0.4.1-2
  * cmajor-0:1.0.3096-1
  * cstop-0:2.0.0-1
  * drumcraker-0:1.2.4-1
  * element-0:1.0.0b2-1
  * firefly-synth-2-0:2.0.9-1
  * floe-0:1.1.2-2
  * gate12-0:1.3.1-2
  * gearmulator-0:2.1.1-1
  * geonkick-0:3.7.0-2
  * gmsynth.lv2-0:0.6.4-1
  * grandorgue-0:3.17.0.0-7
  * jdrummer-0:1.5-1
  * jjazzlab-0:5.1-2
  * libefsw-0:1.5.1-1
  * lmms-mao-weekly-0:1.2.99-30
  * loopino-0:0.9.5-2
  * lpd8editor-0:0.0.18-1
  * lv2-noise-repellent-0:0.2.5-5
  * meters.lv2-0:0.9.27-1
  * midifilter.lv2-0:0.7.6-1
  * midigen.lv2-0:0.4.3-1
  * miniaudicle-0:1.5.5.7-2
  * mod-cabsim-IR-loader-0:0.0.1-1
  * neothesia-0:0.4.0-1
  * neuralrack-0:0.3.1-1
  * non-mixer-xt-0:2.0.12-4
  * noteahead-0:1.5.0-1
  * openboard-0:1.7.4-3
  * organ-0:1.0.4-5
  * piano-0:1.0.5-3
  * premake5-0:5.0.0beta8-1
  * processing-0:4.5.2-2
  * qlcplus-0:5.1.0-1
  * qmidiarp-0:0.7.4-21
  * rack-v2-CVfunk-0:2.0.40-2
  * rack-v2-Gemini-0:2.0.1-2
  * rack-v2-JW-Modules-0:2.0.25-2
  * rack-v2-LempModules-0:2.0.0-2
  * rack-v2-LydD-Modules-0:2.0.20-2
  * rack-v2-ODDSound_MTS_ESP-0:2.0.4-2
  * rack-v2-QuestionableDinner-0:2.0.7-2
  * rack-v2-RestocK-0:2.1.0-2
  * rack-v2-SickoCV-0:2.7.8-2
  * rack-v2-StochasticTelegraph-0:2.0.24-2
  * rack-v2-Stoermelder-P1-0:2.2.0-2
  * rack-v2-pachde-one-0:2.4.0-2
  * rack-v2-thereelpeet-seq-0:2.0.0-2
  * rack-v2-vanTies-0:2.6.4-2
  * rack-v2-voxglitch-0:2.39.0-2
  * radiance-0:0.7.1-1
  * rakarrack-plus-0:1.4.0-4
  * redrose-0:0.6.6-2
  * reevr-0:1.4.0-2
  * retuner-0:1.1.0-1
  * sg-323-0:1.1.0-2
  * snd-0:26.0-4
  * sparta-0:1.8.2-4
  * splash-0:0.11.16-1
  * stepseq.lv2-0:0.6.15-1
  * subhoofer-0:2.2.3-1
  * time12-0:1.2.3-2
  * virtual-midi-controller-0:0.0.1-1
  * vmpc-0:0.9.0.19-1
  * voc-0:1.1.2-3
  * vocoder-0:1.1.1-1
  * wavetable-0:1.0.27-2
  * zrythm-0:1.9.9-3

### Past news

* [2025](news-2025.md)
* [2024](news-2024.md)
* [2023](news-2023.md)
* [2022](news-2022.md)
* [2021](news-2021.md)
