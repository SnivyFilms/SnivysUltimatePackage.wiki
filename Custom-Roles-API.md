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
> Scp | 32 | For roles that gets a random SCP player.
> Revived | 64 | For roles that gets a random revived player.
> Escape | 128 | For roles that gets a random player that just escaped.
> Other | 256 | For any other purpose.
>
> You can combine them, such as a custom zombie having Scp and Revived.
>
> This can be used in other Custom Role plugins as well to quickly setup most custom roles and their spawning methods.

This is useful for plugin devs using this as a base to make their own custom roles with a start team system, without needing to make their own.