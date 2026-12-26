# Fuzz finding `78d666c9dd11`: AddressSanitizer: stack-overflow (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x?) (BuildId: N0caaa5N4bd4f39c71d4de1f7b6N4fd) in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1

The `decoder` fuzz campaign found an input that makes `projects/libpng/fuzz/build/decoder_diff` fail: `input.bin` in this
task's directory (57 bytes, minimized), first on `master` at b2deac0ff2.

Reproduce: build with `sh projects/libpng/fuzz/build.sh`, then run `projects/libpng/fuzz/build/decoder_diff <this task's directory>/input.bin`.
It printed:

```text
    #170 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #171 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #172 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #173 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #174 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #175 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #176 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #177 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #178 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #179 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #180 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #181 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #182 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #183 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #184 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #185 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #186 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #187 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #188 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #189 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #190 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #191 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #192 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #193 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #194 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #195 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #196 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #197 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #198 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #199 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #200 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #201 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #202 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #203 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #204 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #205 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #206 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #207 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #208 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #209 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #210 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #211 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #212 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #213 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #214 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #215 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #216 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #217 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #218 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #219 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #220 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #221 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #222 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #223 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #224 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #225 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #226 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #227 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #228 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #229 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #230 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #231 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #232 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #233 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #234 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #235 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #236 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #237 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #238 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #239 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #240 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #241 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #242 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #243 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #244 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #245 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)
    #246 0x5ac00b in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1 (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac00b) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd)

SUMMARY: AddressSanitizer: stack-overflow (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/libpng/decoder/work/projects/libpng/fuzz/build/decoder_diff+0x5ac007) (BuildId: 80caaa5363684bd4f39c71d4de1f7b69108364fd) in lp_libpng_List_foldr___at___00List_sum___at___00Png_Decoder_Zlib_readImage_spec__1_spec__1
==7==ABORTING
```

## First, classify it

Before changing anything, find out whose fault the failure is, and say which in the summary,
with the evidence (the upstream `file.c:LINE`, the spec clause, the oracle line):

1. **A bug in what this task may change** (`oracle_bug`). The harness found an input on which Png.Decoder (with Quirks.libpng) and Png.Oracle give different outcomes;
the log says whether libpng's reference application sides with one of them. Read the lines of libpng
(projects/libpng/upstream) that decide this input and cite them. If the oracle is the odd one out, fix the oracle (it
mirrors libpng) and add input.bin to the golden vectors (projects/libpng/tests/vectors/README.md). If the decoder is, and
libpng does what the standard says, fix the decoder without changing what it computes on any input the
specification decides (the proofs of libpng/proofs/decode must keep holding: run projects/libpng/tools/verify.sh). If libpng
departs from the standard in a way no field of Png.Spec.Quirks describes, that is a new deviation: do not
invent a field (its witness belongs in checks/, which no task may change); write the input, the libpng
lines and what each side does in your result's `debug` and `followups`, and make no change.
Where libpng itself is what is wrong (a sanitizer report or a leak in libpng's code, or behaviour that contradicts its own
documentation), the oracle stays faithful to libpng and the finding is also an upstream bug (below).
2. **The spec (or the proofs) are wrong too** (`spec_and_oracle_bug`): fixing it properly needs
   files outside this task's `paths`. Do not work around the `paths`. Report
   `"outcome": "spec_broken"` with `spec_issue.kind = "spec_mismatch"`, listing in
   `suggested_fix` every spec and proof file that must change and how. A person widens the task.
3. **Upstream is wrong** (`upstream_c_bug`): the upstream C code violates the format's normative
   rule. Never change the normative spec to match it; whether the oracle follows upstream is up
   to the project (above). Write a report to `projects/libpng/docs/upstream-bugs/78d666c9dd11.md`: the minimal reproducer (this input, or a smaller one),
   what the upstream code does with it and where (`file.c:LINE`), what the format's normative
   rule says instead, and why this is upstream's fault. If the differential harness must get
   past it to keep fuzzing, add a quirk toggle for it where the project keeps them (with its
   entry in the project's deviation ledger, if it has one) instead of changing the normative
   spec. Once the report is on `master`, the fuzz runner files this signature no more, and
   keeps rechecking the input to notice when it stops failing.
4. **The harness is wrong** (`harness_bug`): the fuzz harness compares the wrong things, or
   mishandles the input. If its files are outside this task's `paths`, report `spec_broken` with
   `spec_issue.kind = "paths_too_narrow"`, naming the harness file and the fix.

## Done when

- `projects/libpng/fuzz/build/decoder_diff input.bin` exits 0 on your branch, and the project's checks pass; or, for an
  upstream bug, the report above is written (and the input passes if you added a quirk toggle);
  or you reported `spec_broken`.

The fuzz runner reruns this input on `master` after every round and cancels this task if the
input stops failing there (fixed by another change).
