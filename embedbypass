 function autoAcceptEmbed() {
    if (!window["AUTOEMBED"]) return;
    if ($('.queue_active').attr('title').split("Added by: ")[1].toLowerCase() !== "noodlesmouse") return;
    setTimeout(()=>{
        $("#ytapiplayer .alert button:contains('Embed')").click();
    }, 200);
}
 
if (!window.hasOwnProperty("ONCE")) window["ONCE"] = {};
if (!window.hasOwnProperty("AUTOEMBED")) window["AUTOEMBED"] = true;
 
if (!window.ONCE["autoEmbed"]) {
    window.ONCE["autoEmbed"] = true;
    socket.on("changeMedia", (data)=>{
        if (data["meta"] && data.meta["embed"]) {
            autoAcceptEmbed();
        }
    });
}
 
autoAcceptEmbed();
