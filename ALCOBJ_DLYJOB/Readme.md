# ALCOBJ without DLYJOB
There are times when you need exclusive control of an object, usually a file. A successful `ALCOBJ` command with a lock state of `*EXCL` gives you such control, but you need to handle situations where the command fails because the object is in use by another process.

Developers often use the `DLYJOB` command to pause the job, then loop to retry the `ALCOBJ` command a number of time, using code somethink like this: 

```
             PGM
             DCL        VAR(&RETRY_CNT) TYPE(*DEC) LEN(5 0) VALUE(0)
             DCL        VAR(&RETRY_MAX) TYPE(*DEC) LEN(5 0) VALUE(6)

 RETRY:      ALCOBJ     OBJ((*LIBL/CUSTMAST *FILE *EXCL)) WAIT(1) +
                          CONFLICT(*RQSRLS)
             MONMSG     MSGID(CPF1002) EXEC(DO)
                IF      COND(&RETRY_CNT < &RETRY_MAX) THEN(DO)
                    SNDPGMMSG  MSG('Failed to get *EXCL lock. Retrying')
                    CHGVAR     VAR(&RETRY_CNT) VALUE(&RETRY_CNT + 1)
                    DLYJOB     DLY(300) /* 300 is 5 minutes */
                    GOTO       CMDLBL(RETRY)
                ENDDO
                ELSE       CMD(DO)
                    SNDPGMMSG  MSGID(CPF9898) MSGF(QCPFMSG) +
                                MSGDTA('ABNORNAL END: Failed to get *EXCL lock') +
                                TOPGMQ(*PRV) MSGTYPE(*ESCAPE)
                ENDDO
             ENDDO
             CALL       PGM(MY_PGM)
             DLCOBJ     OBJ((*LIBL/CUSTMAST *FILE *EXCL))
             ENDPGM
```

## This code works, but it has some flaws 

There are two flaws: 

1. While the `DLYJOB` is in effect, the program is stalled. Even if all locks on the object were released, the program will not continue until the `DLYJOB` wait time expires. So in the example above, if all locks were released one second after the `DLYJOB` started, the program would remain paused for 5 minutes. In those 5 minutes another job, or jobs, could have re-locked the file.
2. The code is more complex than needed.

## Code without DLYJOB

In the example above, it is a requirement that if you can't get a *EXCL lock in 30 minutes, the job is terminated.

The requirement can be satisfied with code like this:
```
             PGM
             ALCOBJ     OBJ((*LIBL/CUSTMAST *FILE *EXCL)) WAIT(1800) +
                           CONFLICT(*RQSRLS)
             MONMSG     MSGID(CPF1002) EXEC(DO)
                SNDPGMMSG  MSGID(CPF9898) MSGF(QCPFMSG) +
                            MSGDTA('ABNORNAL END: Failed to get *EXCL lock') +
                            TOPGMQ(*PRV) MSGTYPE(*ESCAPE)
             ENDDO
             CALL       PGM(MY_PGM)
             DLCOBJ     OBJ((*LIBL/CUSTMAST *FILE *EXCL))

             ENDPGM
```
There are two improvements:

1. The program simply waits for up to 30 minutues (1800 seconds) for the `ALCOBJ` to succeed, and the moment the object is no longer locked by another job the program immediately continues with the *EXCL lock in place. 

    No `DLYJOB` looping is needed and there is no chance another job will lock the file while the program is paused.
2. The code is significantly shorter.

## Best Practice (IMHO)
1. Decide how long you can wait before giving up. (The requirement.)
2. Code the `ALCOBJ` `WAIT` parameter with this value (in seconds).
3. Do not use `DLYJOB`.

## Additional Notes
1. The `WAIT` parameter has a maximum value of 32767, which is slightly over 9 hours (9h:6m:7s) which is suitable for an overnight shift. 

    If you need to do something to a file, for example, `RGZPFM`, you could schedule it for an overnight run and it will probably have completed by the next morning. If more than 9 hours are needed you could have the job re-submit itself.
2. Don't forget a `DLCOBJ` when finished with the object! Do not assume that the lock will be released when the program ends.

### S1
The code using `DLYJOB`
### S2
The code without `DLYJOB`