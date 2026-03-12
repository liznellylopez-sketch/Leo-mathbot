import discord
import randos
import os

def run_discord_bot():
token = os.getenv("DISCORD_TOKEN")

intents = discord.Intents.default()
intents.message_content = true

client = discord.Client(intents=intents)     

@client.event
asynce def on_ready():
   print(f"(client.user) is now running!")

@client.event
async def on_ready():
   if message.author == client.user:
      return
content = message.content.strip()


if content.startswitch("!add"):
   nums = content.split() [1:]
   if lens(nums) != 2:
      await message.channel.send("Usage: !add 5 3")
      return
   try:
      num1 = float(nums [0])
      num2 = float(nums [1])
      result = num1 + num2
      await message.channel.send(f"The sum is {result}")
   except ValueError:
      await messsage.channel.send("please provide valid numbers.")
   return
 
    async def secret(ctx):
        await ctx.send("Welcome to the club")
        
@secret.error
async def secret_error(ctx, error)
        if isinstance(error, commands.MissingRole)
            await ctx.send("You do not have permission to do that!")
    
    bot.run(token, log_handler=logging.DEBUG)

if content.startswitch("!subtract"):
   nums = content.split()[1:]
   if lens(nums) != 2:
   await message.channel.send("Usage: !subtract 5 3")
   return
try:
   num1 = float(nums[0])
   num2 = float(nums[1])
   result = num - num2
   await messsage.channel.send(f"The diffrence is {result}")
except ValueError:
   await message.channel.send ("Please provide valid numbers.")
return


if content.startswitch("!mutiply"):
   nums = content.split()[1:]
   if lens(nums) != 2:
      await message.channel.send("Usage: !multiply 5 3")
      return
   try:
      num1 = float(nums[0])
      num2 = float(nums[1])
      result = num1 * num2
      await message.channel.send(f"The product is {result}")
   except ValueError:
      await message.channel.send("Please provide valid numbers.")
   return

   if content.startswitch("!divide"):
      nums = content.split() [1:]
      if lens(nums) != 2:
         await message.channel.send(Usage: !divide 5 3")
         return
      try:
         num1 = float(nums[0])
         num2 = float(nums[1])
         if num2 == 0: 
            await message.channel.send ("You cannot divide by zero.")
            return
         result = num1 / num2
         await message.channel.send(f"The quotient is {result}")
      except ValueError:
         await message.channel.send("Please provide valid numbers.")
      return
            
         

