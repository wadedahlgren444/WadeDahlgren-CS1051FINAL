# WadeDahlgren-CS1051FINAL

HERE IS MY VIDEO LINK -> https://youtu.be/Ou0DA8piMiE



Hi, this is my README file. I hope you liked my final project. I had a ton of fun making it and I learned a lot from it.

While RPG-Maker has a lot of tools to help make it easy to create an rpg, there was a couple challenges I faced. One was making a sound effect pair with the text box, 
as well as making the speed of the textbox slower. I had to create a new file and add some code to help with that. The code langauge for RPG-MakerXP is Ruby, so I used AI to help create the code.

This is the code:

module Typewriter
  SPEED     = 2        # frames per letter (1 = fast, 4 = slow)
  SE_NAME   = "blip"   # file in Audio/SE
  SE_VOLUME = 70
  SE_PITCH  = 100
end

class Bitmap
  alias tw_draw_text draw_text
  def draw_text(*args)
    tw_draw_text(*args)
    if $tw_typing and args.size == 5 and args[4].is_a?(String)
      unless $tw_skip
        if args[4] != " "
          Audio.se_play("Audio/SE/" + Typewriter::SE_NAME,
                        Typewriter::SE_VOLUME, Typewriter::SE_PITCH)
        end
        Typewriter::SPEED.times do
          Graphics.update
          Input.update
          if Input.trigger?(Input::C)
            $tw_skip = true
            break
          end
        end
      end
    end
  end
end

class Window_Message < Window_Selectable
  alias tw_refresh refresh
  def refresh
    self.visible = true
    self.contents_opacity = 255
    $tw_typing = true
    $tw_skip = false
    tw_refresh
    $tw_typing = false
    @tw_done = true
  end

  alias tw_update update
  def update
    tw_update
    if @tw_done
      @tw_done = false
      self.contents_opacity = 255
      @fade_in = false
    end
  end
end


Another challenge was trying to create my own models, of characters and the title screen. I tried to implememnt my own but RPG-Maker only allowed certain types and sizes of models.
My own models ended up looking pretty bad, so I just opted for RPG-Makers own models instead, which is why the title screen is like that. 

I learned a lot about the tools RPG-Maker offered and how to use those tools. Even though I wasn't successful, I learned a lot about the process for designing models for an RPG like this. 

I thoroughly enjoyed the bug testing of this game. It causes me to be creative with solutions and the results were more dynamic than what we did for programming in python in CIS1051. 

