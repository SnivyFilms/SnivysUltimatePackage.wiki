> [!TIP]
> This plugin has its own system to determine if a custom role can spawn, override the base role. A table of available options is below
>
> Start Team | Enum Value | Description
> :---: | :---: | :------
> ClassD | 1 | For roles that gets a random Class-D player.
> Scientist | 2 | For roles that gets a random Scientist player.
> Guard | 4 | For roles that gets a random Guard player.
> Ntf | 8 | For roles that gets a random NTF/MTF player.
> Chaos | 16 | For roles that gets a random Chaos Insurgent player.
> Scp | 32 | For roles that gets any SCP Player.
> Revived | 64 | For roles that gets a random revived player.
> Escape | 128 | For roles that gets a random player that just escaped.
> Other | 256 | For any other purpose.
> Scp049 | 512 | For roles specifically for SCP-049
> SCP079 | 1024 | For roles specifically for SCP-079
> Scp096 | 2048 | For roles specifically for SCP-096
> Scp106 | 4096 | For roles specifically for SCP-106
> Scp173 | 8192 | For roles specifically for SCP-173
> Scp939 | 16384 | For roles specifically for SCP-939
> Scp3114 | 32768 | For roles specifically for SCP-3114
>
> You can combine them, such as a custom zombie having Scp and Revived.
>
> This can be used in other Custom Role plugins as well to quickly setup most custom roles and their spawning methods.
>
> Each SCP has its own start team, so if you make a custom SCP-106 for example, you dont have to worry about a player getting set to a custom SCP-106 while there's also a normal SCP-106 on the field

This is useful for plugin devs using this as a base to make their own custom roles with a start team system, without needing to make their own.