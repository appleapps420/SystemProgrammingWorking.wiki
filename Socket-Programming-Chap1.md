Welcome to the SystemProgrammingWorking wiki!

Socket Programming..
![](https://github.com/appleapps420/SystemProgrammingWorking/blob/master/Images/Scokets1.PNG)

![Unix Domain Diagram](https://github.com/appleapps420/SystemProgrammingWorking/blob/master/Images/Capture2.PNG)

Stream sockets (SOCK_STREAM) provide a reliable, bidirectional, byte-stream communication channel. 
Datagram sockets (SOCK_DGRAM) allow data to be exchanged in the form of messages 
called datagrams. Socket I/O can be performed using the conventional read() and write() system calls, 
or using a range of socket-specific system calls ( ```e.g., send(), recv(), sendto(), and recvfrom() ```). By default, these system calls block if the I/O operation can’t be completed immediately. Nonblocking I/O is also possible, by using the fcntl() F_SETFL operation (Section 5.3) to enable the O_NONBLOCK open file status flag.
```c++
#include <sys/socket.h>
int socket(int domain, int type, int protocol);
Returns file descriptor on success, or –1 on error

#include <sys/socket.h>
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
Returns 0 on success, or –1 on error

#include <sys/socket.h>
int listen(int sockfd, int backlog);

#include <sys/socket.h>
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```
The key point to understand about accept() is that it creates a new socket, and it is this new socket that is connected to the peer socket that performed the connect(). A file descriptor for the connected socket is returned as the function result of the accept() call. Upon return from accept(), this integer is set to indicate the number of bytes of data actually copied into the buffer. If we are not interested in the address of the peer socket, then addr and addrlen should be specified as NULL and 0, respectively. (If desired, we can retrieve the peer’s address later using the getpeername() system call. 
```c++
#include <sys/socket.h>
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);

struct sockaddr {
sa_family_t sa_family; /* Address family (AF_* constant) */
char sa_data[14]; /* Socket address (size varies according to socket domain) */
};
```
**Stream Sockets**
The operation of stream sockets can be explained by analogy with the telephone system:
1. The socket() system call, which creates a socket, is the equivalent of installing a telephone. In order for two applications to communicate, each of them must create a socket. 
2. Communication via a stream socket is analogous to a telephone call. One application must connect its socket to another application’s socket before communication can take place. Two sockets are connected as follows:
a) One application calls bind() in order to bind the socket to a well-known address, and then calls listen() to notify the kernel of its willingness to accept incoming connections. This step is analogous to having a known telephone number and ensuring that our telephone is turned on so that people can call us.
b) The other application establishes the connection by calling connect(), specifying the address of the socket to which the connection is to be made. This is analogous to dialing someone’s telephone number. 
c) The application that called listen() then accepts the connection using accept(). This is analogous to picking up the telephone when it rings. If the accept() is performed before the peer application calls connect(), then the accept() blocks
(“waiting by the telephone”). 
3. Once a connection has been established, data can be transmitted in both directions between the applications (analogous to a two-way telephone conversation) until one of them closes the connection using close(). Communication is performed
using the conventional read() and write() system calls or via a number of socketspecific system calls (such as send() and recv()) that provide additional functionality.

**Datagram Sockets**
![Datagram Image](https://github.com/appleapps420/SystemProgrammingWorking/blob/master/Images/Capture3.PNG)
The operation of datagram sockets can be explained by analogy with the postal system:
1. The socket() system call is the equivalent of setting up a mailbox. (Here, we assume a system like the rural postal service in some countries, which both picks up letters from and delivers letters to the mailbox.) Each application that
wants to send or receive datagrams creates a datagram socket using socket(). 
2. In order to allow another application to send it datagrams (letters), an application uses bind() to bind its socket to a well-known address. Typically, a server binds its socket to a well-known address, and a client initiates communication
by sending a datagram to that address. (In some domains—notably the UNIX domain—the client may also need to use bind() to assign an address to its socket if it wants to receive datagrams sent by the server.)
3. To send a datagram, an application calls sendto(), which takes as one of its arguments  the address of the socket to which the datagram is to be sent. This is analogous to putting the recipient’s address on a letter and posting it. 
4. In order to receive a datagram, an application calls recvfrom(), which may block if no datagram has yet arrived. Because recvfrom() allows us to obtain the address of the sender, we can send a reply if desired. (This is useful if the sender’s socket is bound to an address that is not well known, which is typical of a client.) Here, we stretch the analogy a little, since there is no requirement that a posted letter is marked with the sender’s address. 
5. When the socket is no longer needed, the application closes it using close(). Just as with the postal system, when multiple datagrams (letters) are sent from one address to another, there is no guarantee that they will arrive in the order they were sent, or even arrive at all. Datagrams add one further possibility not present in the postal system: since the underlying networking protocols may sometimes retransmit a data packet, the same datagram could arrive more than once.
```c++
#include <sys/socket.h>
ssize_t recvfrom(int sockfd, void *buffer, size_t length, int flags, struct sockaddr *src_addr, socklen_t *addrlen);

                 Returns number of bytes received, 0 on EOF, or –1 on error

ssize_t sendto(int sockfd, const void *buffer, size_t length, int flags, const struct sockaddr *dest_addr, socklen_t addrlen);
                     Returns number of bytes sent, or –1 on error
```
The src_addr and addrlen arguments are used to obtain or specify the address of the peer socket with which we are communicating. For recvfrom(), the src_addr and addrlen arguments return the address of the remote socket used to send the datagram. (These arguments are analogous to the addr and addrlen arguments of accept(), which return the address of a   connecting peer socket.) The src_addr argument is a pointer to an address structure appropriate to the communication domain. As with accept(), addrlen is a value-result argument. Prior to the call, addrlen should be initialized to the size of the structure pointed to by src_addr; upon return, it contains the number of bytes actually written to this structure. 
Regardless of the value specified for length, recvfrom() retrieves exactly one message from a datagram socket. 

If the size of that message exceeds length bytes, the message is silently truncated to length bytes. If we employ the recvmsg() system call (Section 61.13.2), then it is possible to find out about a truncated datagram via the MSG_TRUNC flag returned in the msg_flags field of the returned msghdr structure. See the recvmsg(2) manual page for details.

Using connect() with Datagram Sockets Even though datagram sockets are connectionless, the connect() system call serves a 
purpose when applied to datagram sockets. Calling connect() on a datagram socket causes the kernel to record a particular address as this socket’s peer. The term connected datagram socket is applied to such a socket. The term unconnected  datagram  socket is applied to a datagram socket on which connect() has not been called (i.e., the default for a new datagram socket).
After a datagram socket has been connected:
􀁺 Datagrams can be sent through the socket using write() (or send()) and are automatically sent to the same peer socket. As with sendto(), each write() call results in a separate datagram. 
􀁺 Only datagrams sent by the peer socket may be read on the socket. 

The obvious advantage of setting the peer for a datagram socket is that we can use simpler I/O system calls when  transmitting data on the socket. We no longer need to use sendto() with dest_addr and addrlen arguments, but can instead use write(). Setting the peer is useful primarily in an application that needs to send multiple datagrams to a single peer (which is typical of some datagram clients).

```c++
#include "us_xfr.h"
#define BACKLOG 5
int
main(int argc, char *argv[])
{
	struct sockaddr_un addr;
	int sfd, cfd;
	ssize_t numRead;
	char buf[BUF_SIZE];
	sfd = socket(AF_UNIX, SOCK_STREAM, 0);
	if (sfd == -1)
		errExit("socket");
	/* Construct server socket address, bind socket to it,
	and make this a listening socket */
	if (remove(SV_SOCK_PATH) == -1 && errno != ENOENT)
		errExit("remove-%s", SV_SOCK_PATH);
	memset(&addr, 0, sizeof(struct sockaddr_un));
	addr.sun_family = AF_UNIX;
	strncpy(addr.sun_path, SV_SOCK_PATH, sizeof(addr.sun_path) - 1);
	if (bind(sfd, (struct sockaddr *) &addr, sizeof(struct sockaddr_un)) == -1)
		errExit("bind");
	if (listen(sfd, BACKLOG) == -1)
		errExit("listen");
	for (;;) { /* Handle client connections iteratively */
			   /* Accept a connection. The connection is returned on a new
			   socket, 'cfd'; the listening socket ('sfd') remains open
			   and can be used to accept further connections. */
		cfd = accept(sfd, NULL, NULL);
		if (cfd == -1)
			errExit("accept");
		/* Transfer data from connected socket to stdout until EOF */
		while ((numRead = read(cfd, buf, BUF_SIZE)) > 0)
			if (write(STDOUT_FILENO, buf, numRead) != numRead)
				fatal("partial/failed write");
		if (numRead == -1)
			errExit("read");
	Sockets: UNIX Domain 1169
		if (close(cfd) == -1)
			errMsg("close");
	}
}
–––––––––––––––––––––––––––––––––––––––––––––––––––––– sockets / us_xfr_sv.c
Listing 57 - 4: A simple UNIX domain stream socket client
–––––––––––––––––––––––––––––––––––––––––––––––––––––– sockets / us_xfr_cl.c
#include "us_xfr.h"
int
main(int argc, char *argv[])
{
	struct sockaddr_un addr;
	int sfd;
	ssize_t numRead;
	char buf[BUF_SIZE];
	sfd = socket(AF_UNIX, SOCK_STREAM, 0); /* Create client socket */
	if (sfd == -1)
		errExit("socket");
	/* Construct server address, and make the connection */
	memset(&addr, 0, sizeof(struct sockaddr_un));
	addr.sun_family = AF_UNIX;
	strncpy(addr.sun_path, SV_SOCK_PATH, sizeof(addr.sun_path) - 1);
	if (connect(sfd, (struct sockaddr *) &addr,
		sizeof(struct sockaddr_un)) == -1)
		errExit("connect");
	/* Copy stdin to socket */
	while ((numRead = read(STDIN_FILENO, buf, BUF_SIZE)) > 0)
		if (write(sfd, buf, numRead) != numRead)
			fatal("partial/failed write");
	if (numRead == -1)
		errExit("read");
	exit(EXIT_SUCCESS); /* Closes our socket; server sees EOF */
}
```
**Datagram Sockets in the UNIX Domain**
The server program (Listing 57-6) first creates a socket and binds it to a well-known address. (Beforehand, the server unlinks the pathname matching that address, in case the pathname already exists.) The server then enters an infinite loop, using recvfrom() to receive datagrams from clients, converting the received text to uppercase, and returning the converted text to the client using the address obtained via recvfrom().
The client program (Listing 57-7) creates a socket and binds the socket to an address, so that the server can send its reply. The client address is made unique by including the client’s process ID in the pathname. The client then loops,  ending each of its command-line arguments as a separate message to the server. After sending each message, the client reads the server response and displays it on standard output.
```c++
int
main(int argc, char *argv[])
{
	struct sockaddr_un svaddr, claddr;
	int sfd, j;
	ssize_t numBytes;
	socklen_t len;
	char buf[BUF_SIZE];
	sfd = socket(AF_UNIX, SOCK_DGRAM, 0); /* Create server socket */
	if (sfd == -1)
		errExit("socket");
	/* Construct well-known address and bind server socket to it */
	if (remove(SV_SOCK_PATH) == -1 && errno != ENOENT)
		errExit("remove-%s", SV_SOCK_PATH);
	memset(&svaddr, 0, sizeof(struct sockaddr_un));
	svaddr.sun_family = AF_UNIX;
	strncpy(svaddr.sun_path, SV_SOCK_PATH, sizeof(svaddr.sun_path) - 1);
	if (bind(sfd, (struct sockaddr *) &svaddr, sizeof(struct sockaddr_un)) == -1)
		errExit("bind");
	/* Receive messages, convert to uppercase, and return to client */
	for (;;) {
		len = sizeof(struct sockaddr_un);
		numBytes = recvfrom(sfd, buf, BUF_SIZE, 0,
			(struct sockaddr *) &claddr, &len);
		if (numBytes == -1)
			errExit("recvfrom");
		printf("Server received %ld bytes from %s\n", (long)numBytes,
			claddr.sun_path);
		for (j = 0; j < numBytes; j++)
			buf[j] = toupper((unsigned char)buf[j]);
		if (sendto(sfd, buf, numBytes, 0, (struct sockaddr *) &claddr, len) !=
			numBytes)
			fatal("sendto");
	}
}
––––––––––––––––––––––––––––––––––––––––––––––––––––– sockets / ud_ucase_sv.c
Sockets : UNIX Domain 1173
	Listing 57 - 7 : A simple UNIX domain datagram client
	––––––––––––––––––––––––––––––––––––––––––––––––––––– sockets / ud_ucase_cl.c
#include "ud_ucase.h"
	int
	main(int argc, char *argv[])
{
	struct sockaddr_un svaddr, claddr;
	int sfd, j;
	size_t msgLen;
	ssize_t numBytes;
	char resp[BUF_SIZE];
	if (argc < 2 || strcmp(argv[1], "--help") == 0)
		usageErr("%s msg...\n", argv[0]);
	/* Create client socket; bind to unique pathname (based on PID) */
	sfd = socket(AF_UNIX, SOCK_DGRAM, 0);
	if (sfd == -1)
		errExit("socket");
	memset(&claddr, 0, sizeof(struct sockaddr_un));
	claddr.sun_family = AF_UNIX;
	snprintf(claddr.sun_path, sizeof(claddr.sun_path),
		"/tmp/ud_ucase_cl.%ld", (long)getpid());
	if (bind(sfd, (struct sockaddr *) &claddr, sizeof(struct sockaddr_un)) == -1)
		errExit("bind");
	/* Construct address of server */
	memset(&svaddr, 0, sizeof(struct sockaddr_un));
	svaddr.sun_family = AF_UNIX;
	strncpy(svaddr.sun_path, SV_SOCK_PATH, sizeof(svaddr.sun_path) - 1);
	/* Send messages to server; echo responses on stdout */
	for (j = 1; j < argc; j++) {
		msgLen = strlen(argv[j]); /* May be longer than BUF_SIZE */
		if (sendto(sfd, argv[j], msgLen, 0, (struct sockaddr *) &svaddr,
			sizeof(struct sockaddr_un)) != msgLen)
			fatal("sendto");
		numBytes = recvfrom(sfd, resp, BUF_SIZE, 0, NULL, NULL);
		if (numBytes == -1)
			errExit("recvfrom");
		printf("Response %d: %.*s\n", j, (int)numBytes, resp);
	}
	remove(claddr.sun_path); /* Remove client socket pathname */
	exit(EXIT_SUCCESS);
}
```
**Creating a Connected Socket Pair: socketpair()**
Sometimes, it is useful for a single process to create a pair of sockets and connect them together. This could be done using two calls to socket(), a call to bind(), and then either calls to listen(), connect(), and accept() (for stream sockets), or a call to connect() (for datagram sockets).
```c++
#include <sys/socket.h>
int socketpair(int domain, int type, int protocol, int sockfd[2]);
```
This socketpair() system call can be used only in the UNIX domain; that is, domain must be specified as AF_UNIX. (This restriction applies on most implementations, and is logical, since the socket pair is created on a single host system.) The socket type may be specified as either SOCK_DGRAM or SOCK_STREAM. The protocol argument must be specified as 0. The sockfd array returns the file descriptors referring to the two connected sockets.
Typically, a socket pair is used in a similar fashion to a pipe. After the socketpair() call, the process then creates a child via fork(). The child inherits copies of the parent’s file descriptors, including the descriptors referring to the socket pair. Thus, the parent and child can use the socket pair for IPC.

**The Linux Abstract Socket Namespace**
We don’t need to worry about possible collisions with existing names in the file system.
􀁺 It is not necessary to unlink the socket pathname when we have finished using the socket. The abstract name is automatically removed when the socket is closed.
􀁺 We don’t need to create a file-system pathname for the socket. This may be useful in a chroot environment, or if we don’t have write access to a file system.
```c++
#include <sys/socket.h>
int socketpair(int domain, int type, int protocol, int sockfd[2]);
Returns 0 on success, or –1 on error
```
To create an abstract binding, we specify the first byte of the sun_path field as a null byte (\0). This distinguishes abstract socket names from conventional UNIX domain socket pathnames, which consist of a string of one or more nonnull bytes terminated by a null byte. The remaining bytes of the sun_path field then define the abstract name for the socket. These bytes are interpreted in their entirety, rather than as a null-terminated string.
```c++
Listing 57-8: Creating an abstract socket binding
––––––––––––––––––––––––––––––––––––––––––––– from sockets/us_abstract_bind.c
struct sockaddr_un addr;
memset(&addr, 0, sizeof(struct sockaddr_un)); /* Clear address structure */
addr.sun_family = AF_UNIX; /* UNIX domain address */
/* addr.sun_path[0] has already been set to 0 by memset() */
strncpy(&addr.sun_path[1], "xyz", sizeof(addr.sun_path) - 2);
/* Abstract name is "xyz" followed by null bytes */
sockfd = socket(AF_UNIX, SOCK_STREAM, 0);
if (sockfd == -1)
errExit("socket");
if (bind(sockfd, (struct sockaddr *) &addr,
sizeof(struct sockaddr_un)) == -1)
errExit("bind");
```