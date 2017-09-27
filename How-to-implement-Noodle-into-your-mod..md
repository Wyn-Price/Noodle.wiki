Its quite easy to impliment Noodle into your own custom dimension. All you have to do is add 1 class and change a few lines of code. 

Please follow [this](Event-Class-Structure) structure to make the new event class.
Once you have your event class, go to your IChunkGenerator class, and at generateChunk, on the line before you create a new chunk, put this
```NoodleEvent event = new NoodleEvent(this, world, x, z, chunkprimer);
        MinecraftForge.EVENT_BUS.post(event);
        chunkprimer = event.getPrimer();
```

Your code then should be working. If not please consult me through the issues page or on the curseforge page