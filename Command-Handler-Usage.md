    //Basic ping command to check the status and delay time of the bot
    command(message, /*Message going into command function */
            'ping', /*Command headed into command function */
            RETURN /*Return from command method, should NOT be used in most situations */=> {
      message.channel.send(`🏓 Latency is ${Date.now() - message.createdTimestamp}ms. API Latency is ${Math.round(client.ws.ping)}ms`);
    })