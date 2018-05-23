Here is a guide to help you understand how to start a `Glo` node.




## :one: - Get Glo

Either download from our website at https://www.haloplatform.tech/downloads.html

OR

Clone the github repo at https://github.com/haloplatform/go-haloplatform

## :two: - Install OR Go to Binary Folder

To install the `glo` client you need to copy it to your operating systems command path.

**Linux** :penguin:

put binary into `/usr/local/bin/`

**Windows** 

Can't easily install in windows, instead just simply `cd` to the correct folder and call the `.exe` directly.

**MacOS**

put binary into `/usr/local/bin/`

> Note for MacOS users: If your terminal tells you that `/usr/local/bin` doesn't exist run `sudo mkdir /usr/local/bin`

## :three: - Use It

In a terminal run: 

```bash
glo --datadir node_data
```

In annother terminal run:

```bash
glo attach node_data/geth.ipc
```



